# Задание 2 (Сервис реакций)

## Стек

- **Laravel**
- **Redis** — храним состояния по лайкам / дизлайкам
- **MySQL** — хранение реакций

---

## End-points

### `/reactions` : POST

```json
{
  // ИД пользователя
  "uid": "string",
  // Состояние -1 (дизлайк) / 0 (нет реакции) / 1 (лайк)
  "state": 1,
  // ИД сущности (допустим все id у нас int)
  "entity_id": 123,
  // Тип сущности
  "entity_type": "string"
}
```

**Response**
```json
{
  "status": "ok"
}
```

---

### `/reactions/count` : GET

```json
{
  "entity_id": 123,
  "entity_type": "string"
}
```

**Response**
```json
{
  "status": "ok",
  "data": "EntityReactionCounter"
}
```

---

### `/reactions/user` : GET

```json
{
  "entity_id": 123,
  "entity_type": "string",
  "uid": "string"
}
```

**Response**
```json
{
  "status": "ok",
  "data": "ReactionDTO"
}
```

---

## Структура БД

### SQL

**Таблица `reactions`**

**Индексы**
- `UNIQUE (uid, entity_type, entity_id)`
- `INDEX (entity_type, entity_id, reaction)` — для расчета реакций сущности
- `INDEX (uid, entity_type, entity_id)` — все реакции пользователя

**Поля**
- `uid: int`
- `entity_type: string`
- `entity_id: int`
- `reaction: TINYINT`

---

## Redis

**reactions_count**

Ключ:
```
r:{entity_type}:{entity_id}
```

Значение:
```json
{
  "l": 1,
  "d": 0
}
```

- `l` — число лайков  
- `d` — число дизлайков  

---

## Структура проекта

### DTO (используем либру Spatia/Data)

**ReactionDTO**
```text
uid: string
state: int
entity_id: int
entity_type: string
```

**ReactionRequestDTO** — наследуется от `ReactionDTO`

**GetUserReactionRequestDTO**
```text
uid: string
entity_id: int
entity_type: string
```

**EntityReactionCounterDTO**
```text
like: int
dislike: int
```

**EntityReactionCounterRequestDTO**
```text
entity_id: int
entity_type: string
```

---

## Контроллер

**ReactionController** содержит три метода:

- `setUserReaction(request: ReactionRequestDTO, action: SetUserReactionAction.set)`  
  Важно провалидировать `reaction (-1, 0, 1)`

- `getUserReaction(request: GetUserReactionRequestDTO, action: GetUserReactionAction)`

- `getEntityReactions(request: EntityReactionCounterRequestDTO, action: GetEntityReactionsAction)`

---

## Actions

**SetUserReactionAction**
- `set(data: ReactionRequestDTO): void`

**GetUserReactionAction**
- `get(data: GetUserReactionRequestDTO, action: GetUserReactionDTO): ReactionDTO`

**GetEntityReactionsAction**
- `get(data: EntityReactionCounterRequestDTO): EntityReactionCounter`

**UpdateCounterAction**
- `update(newReaction: GetUserReactionRequestDTO, oldReaction: GetUserReactionRequestDTO): EntityReactionCounter`

---

## Repository

**ReactionRepository**
- `addReaction(reaction: ReactionRequestDTO): void`
- `getUserReaction(): void`

**CounterReaction**
- `get(entity: EntityReactionCounterRequestDTO): EntityReactionCounter`
- `update(reaction: ReactionRequestDTO)`

---

## Events

**ReactionEvent**

### Listener

Используется преимущественно в синхронном режиме, чтобы уменьшить зависимости.

**UpdateCounterListener**

---

## Логика

### Установка реакции

Внешний сервис делает запрос в сервис реакций на эндпоинт `/reactions : POST`.  
Происходит валидация параметра `reaction (-1 / 0 / 1)`.  
В случае если значение выходит за пределы — возвращается ошибка валидации.

В контроллере происходит вызов экшена, передается DTO-объект.  
Экшен дергает `ReactionRepository.getUserReaction()`, сравнивает состояние из реквеста и состояние из БД.  
Если состояния различны (reaction не совпадает), происходит вызов `ReactionRepository.addReaction()` и диспач события `ReactionEvent`, что в свою очередь приводит к срабатыванию слушателя `UpdateCounterListener`.

Задача `UpdateCounterListener` — обновить в Redis счетчик общего числа лайков / дизлайков.  
Внутри вызывается `UpdateCounterAction.update`, где происходит вычисление новых значений:
- вычесть лайк или дизлайк при смене реакции
- либо увеличить соответствующий счетчик

---

### Получение реакции по сущности

Внешний сервис дергает `/reactions/user : GET`.  
Запрос проходит через контроллер → экшен → репозиторий.  
Репозиторий делает запрос в БД и возвращает данные.

При необходимости, в рамках паттерна Repository, можно организовать кеширование в Redis,  
например в виде HashMap:

```
u:r:{uid} : { entity: int }
```

В результате клиентскому сервису возвращается информация о реакции пользователя на конкретную сущность.

---

### Получение счетчика сущности

`/reactions/count : GET` — стандартная обвязка контроллер → экшен → репозиторий.

Репозиторий в первую очередь обращается к Redis.  
Если данных нет, выполняется агрегация реакций из MySQL,  
результат сохраняется в Redis и возвращается пользователю.

---

## Где можно улучшить

- Добавить массовые маршруты:
  - получить счетчики для нескольких сущностей
  - получить реакции пользователя для нескольких сущностей
  - добавить несколько реакций за один запрос

- Организовать накопительный буфер реакций:
  - накапливать реакции по времени или количеству в Redis
  - затем пакетно писать в MySQL
  - использовать cron и планировщик Laravel

- При увеличении числа запросов и появлении параллельных вызовов возможны ситуации,
  когда несколько запросов одновременно пытаются изменить реакцию одного пользователя
  на одну и ту же сущность.

  В текущем MVP это допустимо, но при дальнейшем развитии системы требуется усилить контроль над такими сценариями.

  Для этого логику установки реакции можно обернуть в транзакцию с блокировкой:
  - сначала фиксируется текущее состояние реакции пользователя
  - затем вычисляется новое состояние
  - после этого принимается решение об обновлении данных

  Такой подход позволяет обрабатывать изменения последовательно
  и исключает принятие решений на основе устаревших данных.

- Дополнительно необходимо добавить уникальное ограничение на уровне базы данных
  по связке пользователь + сущность.

  Это гарантирует, что в системе физически не может существовать более одной реакции
  пользователя на одну сущность и защищает от дублирующих записей
  при конкурентных запросах.

- Обновление счетчиков лайков и дизлайков в Redis выполняется
  на основании факта изменения состояния реакции (старое → новое),
  что исключает двойные инкременты и расхождение счетчиков
  при ретраях и параллельных запросах.
