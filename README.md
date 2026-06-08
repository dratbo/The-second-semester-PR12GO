# Практическая работа №12

Сравнение REST и GraphQL на одной модели Task. Проект собран на базе ПЗ 11.

REST — `go run ./services/tasks/cmd/tasks` (порт 8082)  
GraphQL — `go run .` (порт 8080)

Общий код: `internal/task`, `internal/service`. REST handlers в `internal/httpapi`, GraphQL в `graph/`.

## Шаг 1. Сценарий сравнения

Экран списка задач должен выводить поля id, title, done.

Экран деталей должен выводить поля id, title, description, done.

Дополнительное действие — создание новой задачи.

Для сравнения REST и GraphQL:

- список — GET /v1/tasks и query tasks (поля id, title, done)
- детали — GET /v1/tasks/{id} и query task(id) (поля id, title, description, done)
- создание — POST /v1/tasks и mutation createTask
- обновление done — PATCH /v1/tasks/{id} и mutation updateTask

REST и GraphQL запускаются отдельно, у каждого свой in-memory репозиторий, но стартовые данные одинаковые (t_001, t_002).

## Шаг 2. REST API

GET /v1/tasks — список задач

GET /v1/tasks/{id} — одна задача, например GET /v1/tasks/t_001

POST /v1/tasks — создать задачу  
Content-Type: application/json  
тело: {"title":"...", "description":"..."}  
ответ: созданная задача с id и done: false

PATCH /v1/tasks/{id} — обновить задачу  
тело: {"done": true} (можно и title, description)

DELETE /v1/tasks/{id} — удалить задачу

## Шаг 3. Примеры curl

Запуск REST:

```
go run ./services/tasks/cmd/tasks
```

Список:

```
curl.exe -s http://localhost:8082/v1/tasks
```

Одна задача:

```
curl.exe -s http://localhost:8082/v1/tasks/t_001
```

Создание (bash):

```
curl -s -X POST http://localhost:8082/v1/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Compare REST and GraphQL","description":"PZ12"}'
```

В PowerShell тело удобнее передать из файла:

```
@'
{"title":"Compare REST and GraphQL","description":"PZ12"}
'@ | Set-Content -Path body.json -NoNewline

curl.exe -s -X POST http://localhost:8082/v1/tasks -H "Content-Type: application/json" -d "@body.json"
```

Обновление:

```
curl -s -X PATCH http://localhost:8082/v1/tasks/t_001 \
  -H "Content-Type: application/json" \
  -d '{"done":true}'
```

Удаление:

```
curl.exe -s -X DELETE http://localhost:8082/v1/tasks/t_001
```

## Шаг 4. GraphQL-запросы

Запуск GraphQL (playground на http://localhost:8080/):

```
go run .
```

Запросы выполняются в playground или через POST на http://localhost:8080/query

Список задач (только id, title, done):

```graphql
query {
  tasks {
    id
    title
    done
  }
}
```

Одна задача:

```graphql
query GetTask($id: ID!) {
  task(id: $id) {
    id
    title
    description
    done
  }
}
```

Variables:

```json
{
  "id": "t_001"
}
```

Создание задачи:

```graphql
mutation Create($input: CreateTaskInput!) {
  createTask(input: $input) {
    id
    title
    description
    done
  }
}
```

Variables:

```json
{
  "input": {
    "title": "Compare REST and GraphQL",
    "description": "PZ12"
  }
}
```

Обновление задачи:

```graphql
mutation Update($id: ID!, $input: UpdateTaskInput!) {
  updateTask(id: $id, input: $input) {
    id
    title
    description
    done
  }
}
```

Variables:

```json
{
  "id": "t_001",
  "input": {
    "done": true
  }
}
```

## Шаг 5. Сравнение количества запросов

Сценарий из шага 1: список задач → открыть детали t_001 → отметить done.

### REST (3 HTTP-запроса)

1. GET /v1/tasks — список
2. GET /v1/tasks/t_001 — детали
3. PATCH /v1/tasks/t_001 — обновление done

### GraphQL (3 HTTP-запроса)

1. query tasks { id title done }
2. query GetTask($id) { task { id title description done } }
3. mutation Update — updateTask

### Вывод

В этом сценарии количество обращений одинаковое — по 3. GraphQL сам по себе не уменьшает число запросов, если клиент всё равно делает три отдельные операции.

GraphQL выигрывает не в количестве, а в том, что в каждом ответе можно запросить только нужные поля (см. шаг 6).

### Дополнительно: когда GraphQL даёт меньше запросов

Если экрану нужен список и сразу description для нескольких задач, REST потребует:

- 1 запрос списка
- N запросов деталей (по одному на каждую задачу)

Итого 1 + N HTTP-запросов.

GraphQL можно отправить одним запросом:

```graphql
query {
  tasks {
    id
    title
    done
    description
  }
}
```

Итого 1 HTTP-запрос. Разница заметна, когда клиенту нужны данные разной «глубины» для нескольких сущностей сразу.

## Шаг 6. Сравнение объёма данных

Сценарий: экран списка — клиенту нужны только id, title, done.

### Качественное сравнение (список)

REST GET /v1/tasks возвращает на каждую задачу 4 поля: id, title, description, done.
Экран использует только 3 — поле description лишнее (over-fetching).

GraphQL query { tasks { id title done } } — клиент запросил только нужные поля, description в ответе нет.

### Количественное сравнение (список)

Замер на локально запущенных сервисах:

- REST GET /v1/tasks — 417 байт
- GraphQL query tasks { id title done } — 296 байт

GraphQL-ответ меньше примерно на 29%, потому что нет description у каждой задачи и нет лишних данных.

Пример REST-ответа (фрагмент):

```
[{"id":"t_001","title":"...","description":"...","done":false}, ...]
```

Пример GraphQL-ответа:

```
{"data":{"tasks":[{"id":"t_001","title":"...","done":false}, ...]}}
```

### Сценарий «детали задачи»

Здесь клиенту нужны все 4 поля. REST GET /v1/tasks/t_001 отдаёт ровно их.

- REST — 197 байт
- GraphQL task { id title description done } — 215 байт

На одной задаче REST даже чуть компактнее, потому что у GraphQL есть обёртка data/task. Over-fetching здесь нет — оба варианта подходят.

### Вывод

Over-fetching виден на списке: REST всегда отдаёт полную модель Task, GraphQL позволяет ограничить набор полей под экран. На детальном экране разница в объёме небольшая.

## Шаг 7. Сравнение обработки ошибок

Разобраны три ситуации: задача не найдена, неверный формат данных, пустой title при создании.
JWT в проекте не подключали — сценарий без авторизации не рассматривал.

### 1. Несуществующая задача

REST:

```
GET /v1/tasks/unknown
```

Ответ: HTTP 404 Not Found, тело text/plain — `task not found`

GraphQL:

```graphql
query {
  task(id: "unknown") {
    id
    title
  }
}
```

Ответ: HTTP 200 OK

```
{"data":{"task":null}}
```

Mutation updateTask с unknown id:

```
{"errors":[{"message":"task not found","path":["updateTask"],...}],"data":null}
```

Как клиент понимает ошибку:
- REST — по HTTP-коду 404
- GraphQL query — task: null при коде 200, это неочевидно без проверки data
- GraphQL mutation — массив errors в JSON

### 2. Неверный формат запроса

REST POST /v1/tasks с телом not-json:

HTTP 400 Bad Request, text/plain — `bad json`

GraphQL POST /query с телом broken:

HTTP 400 Bad Request, JSON с errors

### 3. Пустой title при создании

REST POST {"title":"","description":"x"}:

HTTP 400 Bad Request — `title is required`

GraphQL createTask(input: { title: "" }) в нашей схеме проходит (String! не запрещает пустую строку на уровне GraphQL) — валидация слабее, чем в REST.

### Вывод

REST проще для мониторинга: статус 404/400 сразу виден в логах балансировщика и метриках.
GraphQL часто отдаёт 200 даже при ошибке бизнес-логики — нужно смотреть errors или проверять null в data.
Для клиента REST-ошибки понятнее по HTTP-коду. GraphQL удобнее, когда все ответы в одном JSON-формате, но разбор errors сложнее.

Команды для проверки:

```
curl.exe -i http://localhost:8082/v1/tasks/unknown
curl.exe -i -X POST http://localhost:8082/v1/tasks -H "Content-Type: application/json" -d "not-json"
```

GraphQL (unknown task) — query в playground или через файл gql-unknown.json:

```
{"query":"query { task(id: \"unknown\") { id title } }"}
```

## Шаг 8. Документирование и тестирование

Полноценный Swagger/OpenAPI не подключали — сравнение на уровне подходов, как в методичке.

### REST

Документирование:
- несколько URL: /v1/tasks, /v1/tasks/{id}
- операции разделены по HTTP-методам (GET, POST, PATCH, DELETE)
- описание endpoints есть в README проекта
- при необходимости легко добавить Swagger/OpenAPI — один endpoint = одна операция в spec

Тестирование:
- удобно через curl/Postman — URL и метод понятны без доп. инструментов
- на шаге 3 все сценарии проверялись curl.exe
- каждый запрос воспроизводится одной строкой

### GraphQL

Документирование:
- один endpoint POST /query
- схема в graph/schema.graphqls — типы Task, Query, Mutation
- Playground на http://localhost:8080/ с автодополнением
- introspection — схема доступна из IDE/playground (вкладка Docs)

Тестирование:
- удобно в Playground — не нужно помнить URL, пишешь query/mutation
- для запросов с переменными ($id) нужна панель Query Variables
- через curl сложнее — тело JSON с query-строкой, в PowerShell проблемы с экранированием

### Что проще в учебном контексте

REST проще для старта: curl сразу работает, endpoints перечислены в README, ошибки видны по HTTP-коду.

GraphQL удобнее для интерактивной отладки в Playground и когда нужно подбирать набор полей, но нужно знать синтаксис query/mutation и типы из schema.graphqls.

Для отчёта: REST легче документировать списком URL и тестировать curl-ом; GraphQL — самодокументируемая схема и Playground, но порог входа выше.

## Шаг 9. Кэширование (концептуально)

Реализацию кэша в этом проекте не делали — только сравнение подходов.

### REST

GET /v1/tasks и GET /v1/tasks/{id} — разные URL, для них естественно использовать HTTP-кэш и cache-aside (как в ПЗ 9 с Redis):
- ключ кэша привязан к URL, например tasks:list или tasks:t_001
- CDN и прокси (NGINX) понимают GET-запросы и заголовки Cache-Control, ETag
- после PATCH/POST/DELETE можно инвалидировать конкретные ключи

Плюс: стандартные механизмы HTTP, проще настроить на уровне инфраструктуры.

### GraphQL

Один endpoint POST /query — тело запроса каждый раз разное (разные query и поля). Обычный кэш «по URL» почти не работает:
- GET /query?query=... возможен, но длинные query в URL неудобны
- POST по одному адресу не кэшируется прокси так же просто, как GET /v1/tasks

Поэтому в GraphQL чаще используют другие подходы:
- persisted queries — заранее известные запросы с id, их можно кэшировать
- кэш на уровне данных (DataLoader, Redis по id задачи)
- client-side cache (Apollo Client, urql) — кэш по типу и id объекта

### Применительно к нашему Task API

Список задач REST (GET /v1/tasks) — хороший кандидат для Redis-кэша: один ключ, один ответ.

GraphQL query { tasks { id title done } } и query { tasks { id title description done } } — это разные запросы на один endpoint, HTTP-кэш их не различит без дополнительной логики.

### Вывод

REST проще кэшировать стандартными средствами HTTP и reverse proxy. GraphQL требует кэширования на уровне приложения или клиента; единый endpoint усложняет классическое кэширование по URL.

## Шаг 10. Итоговая сравнительная таблица

| Критерий | REST | GraphQL |
|----------|------|---------|
| Структура API | Несколько endpoint (/v1/tasks, /v1/tasks/{id}) | Один endpoint (/query) |
| Выбор полей | Определяет сервер | Определяет клиент |
| Избыточность ответа | Возможна (over-fetching на списке) | Обычно ниже |
| Число запросов (наш сценарий) | 3 (список, детали, update) | 3 (query, query, mutation) |
| Обработка ошибок | Через HTTP-статусы (404, 400) | Часто HTTP 200 + errors или null в data |
| Кэширование | Проще (по URL, Redis как в ПЗ 9) | Сложнее (persisted queries, кэш данных) |
| Документирование | README, можно OpenAPI/Swagger | schema.graphqls, Playground, introspection |
| Тестирование | curl/Postman — проще | Playground — удобно, curl — сложнее |
| Простота внедрения | Выше | Ниже |
| Гибкость для клиента | Ниже | Выше |

### Итоговый вывод

В рамках ПЗ 12 один и тот же CRUD над Task реализован через REST и GraphQL с общим сервисным слоем. Для сценария «список → детали → обновить done» количество сетевых обращений оказалось одинаковым — по три запроса. Преимущество GraphQL проявилось не в числе запросов, а в точности ответа: на экране списка REST возвращал лишнее поле description, GraphQL позволил запросить только id, title, done.

REST проще для понимания и отладки: отдельные URL, понятные HTTP-коды ошибок, удобное тестирование через curl. GraphQL гибче для клиента — можно собирать нужный набор полей в одном запросе, но выше порог входа и сложнее мониторинг ошибок из-за HTTP 200 при task: null или errors.

Кэширование на стороне REST организовать проще — в том числе через Redis по ключам URL, как делали в ПЗ 9. У GraphQL один POST-endpoint, поэтому стандартный HTTP-кэш применяется хуже.

Для учебного backend с простым CRUD REST оказался практичнее. GraphQL имеет смысл, когда у клиента разные экраны с разным набором полей и нужно уменьшить over-fetching или объединить данные в одном запросе. В нашем проекте оба подхода работают корректно, выбор зависит от задач клиента и инфраструктуры.

## Контрольные вопросы

**1. В чём принципиальное отличие REST и GraphQL?**

REST строит API вокруг ресурсов и HTTP: несколько URL, методы GET/POST/PATCH/DELETE, формат ответа задаёт сервер. GraphQL использует один endpoint (обычно POST /query), а клиент в теле запроса описывает, какие данные и поля ему нужны — через query и mutation. REST опирается на стандарт HTTP, GraphQL — на типизированную схему и язык запросов.

**2. Что такое over-fetching и under-fetching?**

Over-fetching — когда сервер возвращает больше данных, чем нужно клиенту. Например, для списка задач нужны id, title, done, а REST отдаёт ещё и description. Under-fetching — когда одного ответа API недостаточно и клиенту приходится делать дополнительные запросы, чтобы собрать все нужные данные для экрана.

**3. Почему GraphQL позволяет клиенту точнее выбирать поля ответа?**

В GraphQL клиент явно перечисляет поля в запросе: tasks { id title done }. Сервер возвращает только то, что запрошено. В REST набор полей фиксирует сервер для каждого endpoint — клиент не может «убрать» лишнее поле из ответа, не меняя API на backend.

**4. Почему REST проще кэшировать стандартными средствами HTTP?**

У REST разные URL для разных ресурсов (GET /v1/tasks, GET /v1/tasks/t_001), и GET-запросы хорошо кэшируются прокси, CDN и браузером по URL и заголовкам Cache-Control, ETag. Можно также использовать Redis с ключами по URL, как в ПЗ 9. У GraphQL один endpoint, часто POST с разным телом — стандартный кэш «по адресу» не различает такие запросы.

**5. Чем отличается обработка ошибок в REST и GraphQL?**

В REST ошибка обычно видна по HTTP-статусу: 404 Not Found, 400 Bad Request. В GraphQL часто приходит HTTP 200, а ошибка — в JSON: массив errors или null в data (например task: null при несуществующем id). REST проще для мониторинга по кодам ответа, GraphQL требует разбора тела ответа.

**6. В каких случаях REST оказывается более практичным решением?**

REST практичен для простого CRUD, публичных API, интеграций через curl/Postman, когда важны HTTP-кэш, логирование по статусам и понятная документация (OpenAPI). Подходит, если у клиентов предсказуемый набор полей и не нужна гибкая сборка данных под каждый экран.

**7. В каких случаях GraphQL может дать преимущества?**

GraphQL выгоден, когда у разных клиентов (web, mobile) разные экраны и нужны разные наборы полей, когда нужно уменьшить over-fetching или получить связанные данные одним запросом. Удобен для frontend-команд, которые сами формируют запрос под UI без изменения backend под каждый экран.

**8. Почему корректное сравнение REST и GraphQL нужно проводить на одном и том же сценарии?**

Иначе сравниваются разные задачи, а не подходы. Если REST-тест — один набор операций, а GraphQL — другой, нельзя объективно оценить число запросов, объём данных и обработку ошибок. В ПЗ 12 оба API работают с одной моделью Task и одним сценарием: список, детали, создание.

**9. Какие сложности возникают при сопровождении GraphQL API?**

Нужно поддерживать схему, резолверы, генерацию кода (gqlgen). Сложнее контролировать нагрузку — клиент может запросить тяжёлый query. Кэширование и мониторинг требуют дополнительных решений. Ошибки не всегда видны по HTTP-коду. Версионирование и обратная совместимость полей схемы требуют дисциплины при изменениях.

**10. Почему для учебных CRUD-сервисов REST часто оказывается проще?**

CRUD хорошо ложится на HTTP-методы и понятные URL. Проще реализовать, протестировать curl-ом, описать в README или Swagger. Меньше зависимостей и порог входа ниже. GraphQL добавляет схему, codegen, playground, но для простого tasks-сервиса выигрыш невелик — как показала ПЗ 12, число запросов то же, а over-fetching на учебном масштабе некритичен.
