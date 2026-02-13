# Express + Passport + MongoDB Atlas

Сервер на `Node.js + Express.js` з автентифікацією через `Passport` та роботою з `MongoDB Atlas`.

## Що реалізовано в цьому HW

Ця версія розширює попередній CRUD і додає оптимізації для великих наборів даних:

- повний CRUD для колекції `users`
- окремі маршрути на курсорах (`MongoDB cursor`) для потокової обробки без `toArray()` для всього результату
- агрегований маршрут зі статистикою (`aggregate + $facet + $group`)

Уся логіка реалізована в `src/routes/users.js` і `src/data/userStore.js` через `User.collection.*`.

## Технології

- Node.js
- Express.js
- Passport.js (`passport-local`)
- express-session
- MongoDB Atlas
- Mongoose
- bcryptjs
- dotenv

## Встановлення та запуск

1. Встановіть залежності:

```bash
npm install
```

2. Створіть `.env`:

```bash
cp .env.example .env
```

3. Заповніть змінні середовища:

```env
PORT=3000
SESSION_SECRET=please_change_me
COOKIE_SECURE=false
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster-url>/<db-name>?retryWrites=true&w=majority
MONGODB_DB=
```

4. Запустіть сервер:

```bash
npm run dev
```

## Авторизація перед CRUD

Маршрути `/users/*` захищені middleware `requireAuth` (`src/middleware/requireAuth.js`), тому спочатку потрібно увійти.

Приклад:

```bash
curl -i -c cookies.txt -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"123456"}'
```

Далі для всіх запитів до `/users/*` використовуйте `-b cookies.txt`.

## Маршрути CRUD для MongoDB

### 1) Читання (`find` + `projection`)

`GET /users`

Підтримує query-параметри:

- `filter` (JSON-об'єкт)
- `projection` (JSON-об'єкт)
- `sort` (JSON-об'єкт)
- `limit` (число, за замовчуванням `50`, максимум `100`)
- `skip` (число, за замовчуванням `0`)

Приклад:

```bash
curl -s -b cookies.txt "http://localhost:3000/users?filter=%7B%22email%22%3A%7B%22%24regex%22%3A%22example.com%24%22%7D%7D&projection=%7B%22email%22%3A1%2C%22createdAt%22%3A1%2C%22_id%22%3A0%7D&sort=%7B%22createdAt%22%3A-1%7D&limit=10&skip=0"
```

Очікувана відповідь:

```json
{
  "total": 1,
  "users": [
    {
      "email": "user@example.com",
      "createdAt": "2026-02-12T13:45:10.901Z"
    }
  ]
}
```

### 2) Створення одного документа (`insertOne`)

`POST /users/insert-one`

```bash
curl -s -b cookies.txt -X POST http://localhost:3000/users/insert-one \
  -H "Content-Type: application/json" \
  -d '{
    "document": {
      "email": "insert.one@example.com",
      "passwordHash": "$2b$12$examplehashvalue"
    }
  }'
```

Очікувана відповідь:

```json
{
  "message": "insertOne completed.",
  "acknowledged": true,
  "insertedId": "67ace7c96d1bcbf6b9a9f111"
}
```

### 3) Створення багатьох документів (`insertMany`)

`POST /users/insert-many`

```bash
curl -s -b cookies.txt -X POST http://localhost:3000/users/insert-many \
  -H "Content-Type: application/json" \
  -d '{
    "documents": [
      { "email": "many.1@example.com", "passwordHash": "hash_1" },
      { "email": "many.2@example.com", "passwordHash": "hash_2" }
    ]
  }'
```

Очікувана відповідь:

```json
{
  "message": "insertMany completed.",
  "acknowledged": true,
  "insertedCount": 2,
  "insertedIds": [
    "67ace7c96d1bcbf6b9a9f112",
    "67ace7c96d1bcbf6b9a9f113"
  ]
}
```

### 4) Оновлення одного документа (`updateOne`)

`PATCH /users/update-one`

```bash
curl -s -b cookies.txt -X PATCH http://localhost:3000/users/update-one \
  -H "Content-Type: application/json" \
  -d '{
    "filter": { "email": "many.1@example.com" },
    "update": { "$set": { "email": "many.1.updated@example.com" } },
    "upsert": false
  }'
```

Очікувана відповідь:

```json
{
  "message": "updateOne completed.",
  "acknowledged": true,
  "matchedCount": 1,
  "modifiedCount": 1,
  "upsertedId": null
}
```

### 5) Оновлення багатьох документів (`updateMany`)

`PATCH /users/update-many`

```bash
curl -s -b cookies.txt -X PATCH http://localhost:3000/users/update-many \
  -H "Content-Type: application/json" \
  -d '{
    "filter": { "email": { "$regex": "many\\." } },
    "update": { "$set": { "role": "student" } },
    "upsert": false
  }'
```

Очікувана відповідь:

```json
{
  "message": "updateMany completed.",
  "acknowledged": true,
  "matchedCount": 2,
  "modifiedCount": 2,
  "upsertedId": null
}
```

### 6) Заміна одного документа (`replaceOne`)

`PUT /users/replace-one`

```bash
curl -s -b cookies.txt -X PUT http://localhost:3000/users/replace-one \
  -H "Content-Type: application/json" \
  -d '{
    "filter": { "email": "many.2@example.com" },
    "replacement": {
      "email": "many.2.replaced@example.com",
      "passwordHash": "new_hash"
    },
    "upsert": false
  }'
```

Очікувана відповідь:

```json
{
  "message": "replaceOne completed.",
  "acknowledged": true,
  "matchedCount": 1,
  "modifiedCount": 1,
  "upsertedId": null
}
```

### 7) Видалення одного документа (`deleteOne`)

`DELETE /users/delete-one`

```bash
curl -s -b cookies.txt -X DELETE http://localhost:3000/users/delete-one \
  -H "Content-Type: application/json" \
  -d '{
    "filter": { "email": "insert.one@example.com" }
  }'
```

Очікувана відповідь:

```json
{
  "message": "deleteOne completed.",
  "acknowledged": true,
  "deletedCount": 1
}
```

### 8) Видалення багатьох документів (`deleteMany`)

`DELETE /users/delete-many`

```bash
curl -s -b cookies.txt -X DELETE http://localhost:3000/users/delete-many \
  -H "Content-Type: application/json" \
  -d '{
    "filter": { "email": { "$regex": "many\\." } }
  }'
```

Очікувана відповідь:

```json
{
  "message": "deleteMany completed.",
  "acknowledged": true,
  "deletedCount": 2
}
```

## Нові маршрути HW-67: курсори та агрегація

### 9) Потокове читання NDJSON через курсор

`GET /users/cursor/ndjson`

Маршрут відкриває MongoDB cursor і віддає документи по одному рядку у форматі NDJSON (`application/x-ndjson`), замість накопичення всіх даних у пам'яті.

Підтримує query-параметри:

- `filter` (JSON-об'єкт)
- `projection` (JSON-об'єкт)
- `sort` (JSON-об'єкт)
- `limit` (default `1000`, max `10000`)
- `skip` (default `0`)
- `batchSize` (опційно, max `500`)

Приклад:

```bash
curl -s -N -b cookies.txt "http://localhost:3000/users/cursor/ndjson?filter=%7B%22email%22%3A%7B%22%24regex%22%3A%22%40example.com%24%22%7D%7D&projection=%7B%22email%22%3A1%2C%22createdAt%22%3A1%7D&sort=%7B%22createdAt%22%3A-1%7D&limit=3&batchSize=2"
```

Очікуваний формат відповіді (кожен JSON на новому рядку):

```json
{"email":"one@example.com","createdAt":"2026-02-12T13:45:10.901Z","id":"67ace7c96d1bcbf6b9a9f112"}
{"email":"two@example.com","createdAt":"2026-02-11T11:00:00.000Z","id":"67ace7c96d1bcbf6b9a9f113"}
{"email":"three@example.com","createdAt":"2026-02-10T09:10:00.000Z","id":"67ace7c96d1bcbf6b9a9f114"}
{"meta":{"streamedCount":3}}
```

### 10) Потоковий HTML через курсор

`GET /users/cursor/page`

Маршрут рендерить HTML список поступово: на кожному кроці cursor читає черговий документ і одразу записує його у відповідь.
Це дозволяє уникнути шаблонізації великого масиву в оперативній пам'яті.

Приклад:

```bash
curl -s -b cookies.txt "http://localhost:3000/users/cursor/page?limit=1000&batchSize=100" > cursor-page.html
```

Що перевіряти:

- HTML повертається одразу, не тільки після повного читання колекції
- у кінці сторінки є `Відрендерено документів: ...`

### 11) Агрегована статистика користувачів

`GET /users/stats/summary`

Маршрут використовує MongoDB aggregation pipeline:

- `$project` дістає домен з `email`
- `$facet` паралельно рахує загальну статистику і топ доменів
- `$group` обчислює `totalUsers`, `uniqueDomainsCount`, min/max `createdAt`

Параметри:

- `topDomainsLimit` (default `5`, max `20`)

Приклад:

```bash
curl -s -b cookies.txt "http://localhost:3000/users/stats/summary?topDomainsLimit=3"
```

Очікувана відповідь:

```json
{
  "message": "Aggregation completed.",
  "statistics": {
    "totalUsers": 1200,
    "uniqueDomainsCount": 14,
    "earliestCreatedAt": "2026-01-01T07:10:00.000Z",
    "latestCreatedAt": "2026-02-13T14:22:40.000Z",
    "topDomains": [
      { "domain": "gmail.com", "usersCount": 340 },
      { "domain": "example.com", "usersCount": 211 },
      { "domain": "outlook.com", "usersCount": 168 }
    ]
  }
}
```

## Тестування нових маршрутів

1. Підготуйте тестові дані в MongoDB (через API):

```bash
curl -s -b cookies.txt -X POST http://localhost:3000/users/insert-many \
  -H "Content-Type: application/json" \
  -d '{
    "documents": [
      { "email": "load.1@gmail.com", "passwordHash": "h1" },
      { "email": "load.2@gmail.com", "passwordHash": "h2" },
      { "email": "load.3@example.com", "passwordHash": "h3" },
      { "email": "load.4@outlook.com", "passwordHash": "h4" }
    ]
  }'
```

2. Перевірте cursor-stream:

```bash
curl -s -N -b cookies.txt "http://localhost:3000/users/cursor/ndjson?limit=2&batchSize=1"
```

Очікування:

- документи приходять по одному рядку
- останній рядок містить `meta.streamedCount`

3. Перевірте aggregation:

```bash
curl -s -b cookies.txt "http://localhost:3000/users/stats/summary?topDomainsLimit=5"
```

Очікування:

- `statistics.totalUsers` збігається з кількістю документів у колекції
- `statistics.topDomains` містить домени та кількість користувачів

4. Опційно перевірте результат напряму в MongoDB Atlas (Data Explorer):

```javascript
db.users.countDocuments({})
```

Отримане число має збігатися з `statistics.totalUsers` у відповіді `/users/stats/summary`.

## Як оптимізації покращують роботу з великими даними

- Cursor-маршрути обробляють документи частинами (`batchSize`) і не вимагають зберігання всього результату у масиві.
- NDJSON/HTML streaming дозволяє віддавати перші дані клієнту раніше, ще під час читання колекції.
- Aggregation виконує обчислення на стороні MongoDB, зменшуючи обсяг післяобробки в Node.js.

## Де саме реалізовані методи MongoDB

- `insertOne` -> `insertOneUser()` у `src/data/userStore.js`, маршрут `POST /users/insert-one` у `src/routes/users.js`
- `insertMany` -> `insertManyUsers()` у `src/data/userStore.js`, маршрут `POST /users/insert-many` у `src/routes/users.js`
- `find` + `projection` -> `findUsers()` у `src/data/userStore.js`, маршрут `GET /users` у `src/routes/users.js`
- `cursor find` -> `getUsersCursor()` у `src/data/userStore.js`, маршрути `GET /users/cursor/ndjson` і `GET /users/cursor/page` у `src/routes/users.js`
- `aggregate` -> `aggregateUsersStatistics()` у `src/data/userStore.js`, маршрут `GET /users/stats/summary` у `src/routes/users.js`
- `updateOne` -> `updateOneUser()` у `src/data/userStore.js`, маршрут `PATCH /users/update-one` у `src/routes/users.js`
- `updateMany` -> `updateManyUsers()` у `src/data/userStore.js`, маршрут `PATCH /users/update-many` у `src/routes/users.js`
- `replaceOne` -> `replaceOneUser()` у `src/data/userStore.js`, маршрут `PUT /users/replace-one` у `src/routes/users.js`
- `deleteOne` -> `deleteOneUser()` у `src/data/userStore.js`, маршрут `DELETE /users/delete-one` у `src/routes/users.js`
- `deleteMany` -> `deleteManyUsers()` у `src/data/userStore.js`, маршрут `DELETE /users/delete-many` у `src/routes/users.js`

## Додатково

- `GET /users/page` лишився доступним і відображає дані з MongoDB у HTML.
- Для фільтру за id можна передавати `id` або `_id` у `filter`. Якщо це валідний ObjectId, він автоматично конвертується.
