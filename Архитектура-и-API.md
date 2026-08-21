# Архитектура и API

Здесь фиксируется проверенное понимание архитектурных границ, API-контрактов и реализованных цепочек выполнения ShareTrip.

## Запуск приложения

Карта ниже подтверждена кодом `main` на коммите [`07636bb`](https://github.com/anton415/share_trip/tree/07636bb) в рамках [issue #25](https://github.com/anton415/share_trip/issues/25).

### Порядок выполнения `main`

1. `application.NewLogger()` создаёт JSON-логгер, назначает его логгером по умолчанию и открывает `logs/app.log`.
2. `context.Background()` создаёт корневой контекст запуска.
3. `db.FromEnv().DSN()` собирает строку подключения, а `db.NewPool(...)` создаёт pool PostgreSQL и сразу проверяет соединение через `Ping`.
4. `prometheus.NewRegistry()` создаёт отдельный реестр collectors.
5. `observability.New(registry)` создаёт метрики ShareTrip и регистрирует их вместе с Go/process collectors.
6. `repositories.NewPostgresTripRepository(pool, appMetrics)` создаёт PostgreSQL-репозиторий поездок.
7. `service.NewTripService(tripRepository, pool, appMetrics)` создаёт сервис поездок и доменный use case.
8. `api.NewServer(tripService, pool, registry)` создаёт HTTP-адаптер.
9. `fiber.New()` создаёт HTTP-приложение и маршрутизатор без открытия сетевого порта.
10. В Fiber последовательно регистрируются correlation middleware, HTTP metrics middleware и маршруты `Server`.
11. Адрес читается из `HTTP_ADDR`; значение по умолчанию — `:8080`.
12. `app.Listen(addr)` открывает сетевой адрес и начинает принимать запросы.

Упрощённая последовательность основного wiring:

```text
logger → startup context → pool → registry → appMetrics → tripRepository → tripService → server
→ Fiber app → Correlation → HTTP metrics → routes → Listen
```

Это порядок строк в `main`, а не утверждение, что каждый соседний объект зависит от предыдущего. Например, `pool` и `registry` — независимые ветви, которые создаются последовательно и сходятся в последующих объектах.

### Граф зависимостей

Стрелка `A → B` означает, что `A` передаётся или регистрируется в `B` и должен существовать к этому моменту.

```mermaid
flowchart TD
    ENV["DB_* → DSN"] --> POOL["pgxpool.Pool"]
    CTX["startup context"] --> POOL

    REG["prometheus.Registry"] -->|Registerer| METRICS["observability.Metrics"]

    POOL --> REPO["PostgresTripRepository"]
    METRICS --> REPO

    REPO --> SERVICE["TripService"]
    POOL -->|транзакции| SERVICE
    METRICS --> SERVICE

    SERVICE -->|TripService interface| SERVER["api.Server"]
    POOL -->|Pinger interface| SERVER
    REG -->|Gatherer interface| SERVER

    LOGGER["slog.Logger"] --> CORR["Correlation middleware"]
    METRICS --> HTTPMETRICS["HTTP metrics middleware"]

    CORR --> APP["Fiber app"]
    HTTPMETRICS --> APP
    SERVER --> ROUTES["bound route handlers"]
    ROUTES --> APP
    APP --> LISTEN["Listen HTTP_ADDR"]
```

`pool` соединяет приложение с PostgreSQL, но разные потребители используют его по разным причинам:

- repository выполняет запросы и сохраняет данные;
- service открывает транзакции на границе бизнес-операции;
- server видит pool только как `Pinger` и проверяет базу в `/ready`.

Аналогично один `registry` выполняет две роли:

- `Registerer` принимает регистрацию collectors при создании `appMetrics`;
- `Gatherer` собирает их значения для ответа `/metrics`.

### Ответственность объектов

| Объект | Ответственность | Прямые зависимости |
|---|---|---|
| `pool` | Управляет соединениями с PostgreSQL; при создании проверяет доступность базы | startup context, DSN |
| `registry` | Хранит зарегистрированные Prometheus collectors и собирает их значения | нет зависимостей приложения |
| `appMetrics` | Предоставляет HTTP-, service- и repository-счётчики и гистограммы | `registry` как `Registerer` |
| `tripRepository` | Выполняет PostgreSQL-запросы и измеряет repository operations | `pool`, `appMetrics` |
| `tripService` | Проверяет команды, координирует use cases и задаёт транзакционные границы | `tripRepository`, `pool`, `appMetrics` |
| `server` | Связывает HTTP handlers с сервисом, readiness-проверкой и выдачей метрик | `tripService`, `pool` как `Pinger`, `registry` как `Gatherer` |
| `Fiber app` | Хранит middleware и маршруты, маршрутизирует запросы и запускает HTTP listener | зарегистрированные middleware и handlers |

### Жизненный цикл ресурсов и ошибки запуска

- Файл лога закрывается отложенным `logFile.Close()` при нормальном возврате из `main`.
- Pool закрывается отложенным `pool.Close()` при нормальном возврате из `main`.
- Ошибка создания логгера или pool завершает запуск до HTTP listener.
- `NewPool` не только создаёт pool, но и выполняет `Ping` с таймаутом 3 секунды.
- `observability.New` регистрирует collectors через `MustRegister`; ошибка регистрации приводит к panic.
- `app.Listen` — единственная точка, после которой приложение принимает сетевые запросы.
- В `main` нет обработки сигналов и вызова `app.Shutdown`, поэтому явный graceful shutdown не настроен.
- Вызов `log.Fatal` завершает процесс через `os.Exit(1)`, поэтому зарегистрированные `defer` в этом случае не выполняются.

## HTTP-конвейер

Middleware регистрируются до маршрутов и выполняются в порядке регистрации:

```mermaid
flowchart LR
    REQUEST["HTTP request"] --> CORR["Correlation"]
    CORR --> METRICS["HTTP metrics"]
    METRICS --> HANDLER["Route handler"]
    HANDLER --> RESPONSE["HTTP response"]
```

`Correlation` принимает `X-Request-Id` клиента или создаёт UUID, добавляет его в response header и помещает request-aware logger в Fiber user context. HTTP metrics middleware вызывает следующий handler через `c.Next()`, а на обратном ходе фиксирует число запросов и длительность с labels `method`, шаблонным `path` и `status`. Для ненайденного маршрута используется `path="unmatched"`.

## Зарегистрированные маршруты

| Метод | Полный путь | Handler | Назначение |
|---|---|---|---|
| `GET` | `/ready` | `ready` | Проверить PostgreSQL через `Ping`; вернуть `200` или `503` |
| `GET` | `/metrics` | `metricsHandler` | Выдать collectors из `registry` в формате Prometheus |
| `POST` | `/trip/create` | `createTrip` | Создать поездку |
| `POST` | `/trip/publish` | `moveTripDraftToPublished` | Опубликовать черновик поездки |
| `GET` | `/trip/:id` | `getTripByID` | Получить поездку по path parameter `id` |

`router.Group("/trip")` добавляет общий префикс к трём вложенным маршрутам. Маршрут определяется одновременно HTTP-методом и путём: например, `GET /trip/create` соответствует параметризованному `GET /trip/:id` со значением `id = "create"`, а не POST-handler создания.

## Подтверждающий код

- [`cmd/sharetrip/main.go`](https://github.com/anton415/share_trip/blob/07636bb/cmd/sharetrip/main.go) — порядок wiring и запуск Fiber.
- [`internal/db/postgres.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/db/postgres.go) — конфигурация pool и startup ping.
- [`internal/observability/metrics/metrics.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/observability/metrics/metrics.go) — создание и регистрация collectors.
- [`internal/repositories/trip.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/repositories/trip.go) — PostgreSQL repository и его метрики.
- [`internal/service/trip.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/service/trip.go) и [`transaction.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/service/transaction.go) — orchestration и транзакционная граница.
- [`internal/api/server.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/api/server.go) — интерфейсы server и маршруты.
- [`internal/api/ready.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/api/ready.go) и [`metrics.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/api/metrics.go) — readiness и выдача Prometheus metrics.
- [`internal/api/middleware/correlation.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/api/middleware/correlation.go) и [`http_metrics_middleware.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/api/http_metrics_middleware.go) — HTTP middleware.

[[← На главную|Home]]
