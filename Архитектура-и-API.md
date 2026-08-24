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

## Создание поездки: `POST /trip/create`

Контракт ниже подтверждён production-кодом на коммите [`07636bb`](https://github.com/anton415/share_trip/tree/07636bb) в рамках [issue #23](https://github.com/anton415/share_trip/issues/23). Граница API/service и механика валидации разобраны в [issue #24](https://github.com/anton415/share_trip/issues/24). Успешная ветвь также подтверждена интеграционным тестом `TestServer_CreateTrip`.

### Роль JSON и request DTO

Тело HTTP-запроса передаётся между клиентом и сервером как последовательность байтов. JSON задаёт общий текстовый формат для структурированных данных, а `CreateTripRequest` является DTO на HTTP-границе приложения. JSON-теги связывают внешние имена в `camelCase`, например `driverId`, с полями Go, например `DriverID`.

Для разбора JSON клиент указывает `Content-Type: application/json`. Тело запроса имеет следующий контракт:

| Поле JSON | Тип Go | Проверка |
|---|---|---|
| `driverId` | `string` | После `TrimSpace` строка не должна быть пустой; формат UUID не проверяется |
| `fromPoint` | `string` | После `TrimSpace` строка не должна быть пустой |
| `toPoint` | `string` | После `TrimSpace` строка не должна быть пустой |
| `departureTime` | `time.Time` | JSON-строка времени в формате RFC3339; момент должен быть строго позже `time.Now()` |
| `availableSeats` | `int` | Целое число больше нуля |

Пример корректного тела:

```json
{
  "driverId": "d8958b8b-66a7-4d67-80ad-3ffbe796db4f",
  "fromPoint": "Moscow",
  "toPoint": "Saint Petersburg",
  "departureTime": "2099-01-15T09:00:00Z",
  "availableSeats": 3
}
```

### Путь запроса и ответа

```text
HTTP JSON
→ Fiber BodyParser
→ api.CreateTripRequest
→ service.CreateTripCommand
→ service validation
→ domain.CreateTripRequest
→ domain.Trip со status=draft
→ PostgreSQL: trips и trip_history
→ domain.Trip с id и timestamps
→ newCreateTripResponse
→ api.CreateTripResponse
→ HTTP JSON, 201 Created
```

`BodyParser` декодирует JSON в request DTO. Handler переводит DTO в команду сервиса; при этом внешнее `availableSeats` становится внутренним `Seats`. Сервис проверяет значения и открывает транзакцию. Доменный use case создаёт `Trip` со статусом `draft`, а repository сохраняет поездку и запись её истории. База возвращает полный `Trip` с `id`, `createdAt` и `updatedAt`. Presenter `newCreateTripResponse` переводит доменную модель в публичный response DTO, после чего Fiber кодирует его в JSON.

### Граница API DTO и service command

`api.CreateTripRequest` не передаётся в service напрямую. Handler явно преобразует его в `service.CreateTripCommand`:

| Тип | Роль | Детали своего слоя |
|---|---|---|
| `api.CreateTripRequest` | Вход HTTP-адаптера | JSON-теги, внешнее имя `availableSeats` |
| `service.CreateTripCommand` | Вход сценария создания | Не зависит от HTTP/JSON, использует внутреннее имя `Seats` |

Такое преобразование сохраняет направление зависимости `api → service`. Если service начнёт принимать тип из package `api`, ему потребуется импортировать `api`, который уже импортирует `service`, и возникнет запрещённый в Go цикл импортов. Отдельная команда также позволяет вызвать один service из другого адаптера, например обработчика очереди или CLI, без создания HTTP DTO.

### Роль `TripService.CreateTrip`

Service координирует выполнение сценария:

1. запоминает время начала операции и готовит результат для service-метрик;
2. проверяет `CreateTripCommand` до открытия транзакции;
3. при ошибке валидации возвращает пустой `domain.Trip` и категорию `ErrValidation`, не вызывая transaction, use case и repository;
4. для валидной команды открывает транзакцию;
5. переводит command в `domain.CreateTripRequest` и вызывает доменный use case;
6. при ошибке транзакции или use case помечает результат как internal error и оборачивает исходную ошибку через `%w`;
7. при успехе возвращает созданный `domain.Trip`.

Таким образом, service отвечает за общую для любых адаптеров валидацию, orchestration, транзакционную границу и метрики операции. HTTP-разбор и формирование HTTP-ответа остаются в package `api`, а создание доменной сущности — в package `domain`.

### Механизмы Go в валидации

| Механизм | Как используется | Существенная деталь |
|---|---|---|
| `strings.TrimSpace` | Определяет, состоит ли строка только из пробельных Unicode-символов | Возвращает новую строку; исходное значение команды не обрезается и после успешной проверки сохраняется как было передано |
| `time.Now` и `Time.After` | Проверяют, что `DepartureTime` строго позже текущего момента | Прошлое, равный момент и zero value `time.Time` не проходят |
| `errors.Join` | Объединяет sentinel `ErrValidation` и одну конкретную причину | Создаёт дерево ошибок, а не stack trace; текст двух ошибок разделяется переводом строки |
| `errors.Is` | Ищет `ErrValidation` в дереве обёрнутой ошибки | API узнаёт категорию независимо от конкретной причины и выбирает `400 Bad Request` |

Например:

```go
err := errors.Join(
    ErrValidation,
    errors.New("from_point is required"),
)

errors.Is(err, ErrValidation) // true
```

Структурно результат выглядит так:

```text
joined error
├── ErrValidation
└── from_point is required
```

`errors.Is` ищет конкретное значение или категорию ошибки. Если требуется найти ошибку определённого Go-типа и получить доступ к её полям, для этого предназначен `errors.As`.

### Успешный ответ

Успех возвращается как `201 Created`, потому что операция создаёт новый ресурс. Пример формы ответа:

```json
{
  "id": "80f4be53-d909-47bd-8a2d-612fd06966c6",
  "driverId": "d8958b8b-66a7-4d67-80ad-3ffbe796db4f",
  "fromPoint": "Moscow",
  "toPoint": "Saint Petersburg",
  "departureTime": "2099-01-15T09:00:00Z",
  "availableSeats": 3,
  "status": "draft",
  "createdAt": "2026-08-24T08:45:07Z",
  "updatedAt": "2026-08-24T08:45:07Z"
}
```

Поля `driverId`, `fromPoint`, `toPoint`, `departureTime` и `availableSeats` переносятся из запроса. `id`, `status`, `createdAt` и `updatedAt` появляются в результате создания поездки.

### Ошибочные запросы

Синтаксическая корректность JSON и корректность значений проверяются на разных этапах:

| Сценарий | Где запрос прекращает обработку | HTTP-статус | Тело ответа |
|---|---|---:|---|
| Сломанный JSON, несовместимый тип или неразбираемое время | `BodyParser` | `400 Bad Request` | `{"code":"VALIDATION_ERROR","message":"invalid request body"}` |
| JSON разобран, но нарушено правило команды | service validation | `400 Bad Request` | `{"code":"VALIDATION_ERROR","message":"validation error\n<причина>"}` |
| Непредусмотренная ошибка service/repository/transaction | общий mapper ошибок | `500 Internal Server Error` | `{"code":"INTERNAL_ERROR","message":"internal server error"}` |

Например, тело `{"driverId": }` синтаксически неверно: `BodyParser` возвращает ошибку, поэтому сервис не вызывается. Если корректный JSON не содержит `fromPoint`, `BodyParser` оставляет `request.FromPoint` пустой строкой, а сервис возвращает первую обнаруженную ошибку:

```json
{
  "code": "VALIDATION_ERROR",
  "message": "validation error\nfrom_point is required"
}
```

Service validation проверяет условия строго по порядку:

| Порядок | Невалидное значение | Причина ошибки |
|---:|---|---|
| 1 | `strings.TrimSpace(DriverID) == ""` | `driver_id is required` |
| 2 | `strings.TrimSpace(FromPoint) == ""` | `from_point is required` |
| 3 | `strings.TrimSpace(ToPoint) == ""` | `to_point is required` |
| 4 | `!DepartureTime.After(time.Now())` | `departure_time must be in the future` |
| 5 | `Seats <= 0` | `seats must be greater than zero` |

Каждый `if` немедленно возвращает результат `errors.Join(ErrValidation, причина)`. Поэтому сообщается только первая обнаруженная причина, а не все нарушения сразу. Например, при пустом `FromPoint` и `Seats = 0` возвращается только `from_point is required`; транзакция и repository не вызываются.

### Граница тестового покрытия

`TestServer_CreateTrip` формирует request DTO, сериализует его через `json.Marshal`, отправляет `POST /trip/create` с `Content-Type: application/json`, проверяет `201 Created`, декодирует response DTO и сравнивает поля. Тест подтверждает успешную ветвь, включая непустые `id`, `createdAt`, `updatedAt` и статус `draft`.

На коммите `07636bb` тесты создания поездки не покрывают сломанный JSON, несовместимые типы, отсутствующие или некорректные значения, ответы `400` и fallback `500`. Эти ветви зафиксированы выше по фактическому production-коду, а не по тестовым сценариям.

## Подтверждающий код

- [`cmd/sharetrip/main.go`](https://github.com/anton415/share_trip/blob/07636bb/cmd/sharetrip/main.go) — порядок wiring и запуск Fiber.
- [`internal/db/postgres.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/db/postgres.go) — конфигурация pool и startup ping.
- [`internal/observability/metrics/metrics.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/observability/metrics/metrics.go) — создание и регистрация collectors.
- [`internal/repositories/trip.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/repositories/trip.go) — PostgreSQL repository и его метрики.
- [`internal/service/trip.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/service/trip.go) и [`transaction.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/service/transaction.go) — orchestration и транзакционная граница.
- [`internal/api/server.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/api/server.go) — интерфейсы server и маршруты.
- [`internal/api/create_trip.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/api/create_trip.go) и [`presenter.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/api/presenter.go) — HTTP DTO, `BodyParser`, преобразование response и статусы создания поездки.
- [`internal/domain/create_trip.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/domain/create_trip.go) и [`trip.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/domain/trip.go) — создание доменной поездки в статусе `draft`.
- [`internal/api/create_trip_test.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/api/create_trip_test.go) — интеграционный тест успешного HTTP-контракта создания поездки.
- [`internal/api/ready.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/api/ready.go) и [`metrics.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/api/metrics.go) — readiness и выдача Prometheus metrics.
- [`internal/api/middleware/correlation.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/api/middleware/correlation.go) и [`http_metrics_middleware.go`](https://github.com/anton415/share_trip/blob/07636bb/internal/api/http_metrics_middleware.go) — HTTP middleware.

[[← На главную|Home]]
