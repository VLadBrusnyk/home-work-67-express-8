<div align="center">

# 🚀 Express + PUG + EJS + Cookies + Passport Sessions

[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4.x-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com/atlas)
[![Passport](https://img.shields.io/badge/Passport-Local-34E27A?style=flat-square&logo=passport&logoColor=white)](http://www.passportjs.org/)

**Сервер на Node.js + Express** зі змішаними шаблонізаторами (PUG/EJS), статичними файлами, підтримкою cookies для теми та авторизацією через **Passport (Local)** з **сесіями** (express-session).

</div>

## 🛠 Встановлення та запуск

```bash
# Встановлення залежностей
npm install

# Запуск сервера
npm start

# Або з автоперезавантаженням (nodemon)
npm run start-local
```

> 💡 **Tip:** Для інтеграції з MongoDB Atlas створіть файл `.env` (або використайте приклад `.env.example`).

---

## ⚙️ Конфігурація

### Основні змінні середовища

| Змінна               | Опис                             | За замовчуванням    |
| -------------------- | -------------------------------- | ------------------- |
| `PORT`               | Порт сервера                     | `3000`              |
| `SESSION_SECRET`     | Секрет для сесій express-session | dev-значення        |
| `SESSION_MAX_AGE_MS` | Тривалість сесійної cookie       | 7 днів              |
| `COOKIE_SAMESITE`    | Політика SameSite для cookies    | `lax`               |
| `COOKIE_SECURE`      | Cookies лише по HTTPS            | `true` у production |

### 🍃 MongoDB Atlas

Проєкт підтримує читання та повний CRUD зі статтями в MongoDB Atlas через **Mongoose**.

| Змінна        | Опис                                          |
| ------------- | --------------------------------------------- |
| `MONGODB_URI` | Рядок підключення Atlas (`mongodb+srv://...`) |
| `MONGODB_DB`  | Назва бази (опційно)                          |

---

## 🌐 HTML-сторінки (SSR)

| Метод | Маршрут                | Опис                       | Шаблонізатор |
| ----- | ---------------------- | -------------------------- | ------------ |
| `GET` | `/`                    | Лічильник переглядів сесії | —            |
| `GET` | `/users`               | Список користувачів        | PUG          |
| `GET` | `/users/:userId`       | Деталі користувача         | PUG          |
| `GET` | `/articles`            | Список статей              | EJS          |
| `GET` | `/articles/:articleId` | Деталі статті              | EJS          |

### 🗄 SSR зі статтями з MongoDB

| Метод | Маршрут                   | Опис                                         |
| ----- | ------------------------- | -------------------------------------------- |
| `GET` | `/db/articles`            | Читає статті з MongoDB (колекція `articles`) |
| `GET` | `/db/articles/:articleId` | Читає одну статтю з MongoDB по `_id`         |

> 🔒 **Захищено:** Обидва маршрути вимагають авторизації

---

## 📡 JSON API

> 🔐 **Всі API маршрути вимагають активну сесію** (cookie `connect.sid` після логіну)

### 👥 Users API

**Базовий шлях:** `/api/users`

| Метод    | Маршрут              | Опис                 | Body                  |
| -------- | -------------------- | -------------------- | --------------------- |
| `GET`    | `/api/users`         | Список користувачів  | —                     |
| `GET`    | `/api/users/:userId` | Деталі користувача   | —                     |
| `POST`   | `/api/users`         | Створити користувача | `username`_, `email`_ |
| `PUT`    | `/api/users/:userId` | Замінити користувача | повний об'єкт         |
| `PATCH`  | `/api/users/:userId` | Частково оновити     | часткові дані         |
| `DELETE` | `/api/users/:userId` | Видалити користувача | —                     |

### 🍃 MongoDB Articles API (Atlas CRUD)

**Базовий шлях:** `/api/db/articles` (авторизація обов'язкова, працює напряму з MongoDB Atlas)

| Метод/шлях                          | Операція     | Нотатки                                                             |
| ----------------------------------- | ------------ | ------------------------------------------------------------------- |
| `GET /api/db/articles`              | `find`       | Підтримує `?fields=title,author` та `?q=` для пошуку і проекції     |
| `GET /api/db/articles/cursor`       | `find`       | Повертає NDJSON потік через cursor (не тримає весь масив у памʼяті) |
| `GET /api/db/articles/stats`        | `aggregate`  | Агрегаційна статистика (загальні метрики + по авторах)              |
| `POST /api/db/articles`             | `insertOne`  | Body: `{ "title": "...", "author"?, "body"? }`                      |
| `POST /api/db/articles/bulk`        | `insertMany` | Body: `{ "items": [ { "title": "..." }, ... ] }`                    |
| `PATCH /api/db/articles/:id`        | `updateOne`  | Body: часткові поля, застосовується через `$set`                    |
| `PUT /api/db/articles/:id`          | `replaceOne` | Body: повний документ (title обов'язково)                           |
| `POST /api/db/articles/update-many` | `updateMany` | Body: `{ "filter": { ... }, "update": { ... } }`                    |
| `DELETE /api/db/articles/:id`       | `deleteOne`  | Видаляє один документ за `_id`                                      |
| `POST /api/db/articles/delete-many` | `deleteMany` | Body: `{ "filter": { ... } }`                                       |

---

## 📝 Короткий опис нових маршрутів

- `GET /api/db/articles/cursor` — віддає статті потоково через cursor у форматі NDJSON, без завантаження всього масиву в памʼять.
- `GET /api/db/articles/stats` — повертає агрегаційну статистику по статтях (загальні метрики та дані по авторах).

## 🧭 Cursor-based маршрути (оптимізація для великих даних)

Маршрут `GET /api/db/articles/cursor` використовує **MongoDB cursor** (через Mongoose `cursor()`), щоб віддавати дані потоково у форматі **NDJSON**. Це дозволяє обробляти великі обʼєми даних без зберігання всіх документів у масиві на сервері.

**Параметри запиту:**

- `author` — фільтр за автором
- `title` — фільтр за назвою
- `q` — пошук по `title` або `body` (regex, case-insensitive)
- `fields` — проєкція полів (наприклад, `title,author`)
- `limit` — максимальна кількість документів
- `batchSize` — розмір батчу для курсора (за замовчуванням `100`)

## 🍪 Cookies: збереження теми

Cookie-parser підключений глобально. Маршрути для налаштувань теми:

| Метод  | Маршрут              | Опис                                                      |
| ------ | -------------------- | --------------------------------------------------------- |
| `GET`  | `/preferences/theme` | Повертає поточну тему з cookie (за замовчуванням `light`) |
| `POST` | `/preferences/theme` | Зберігає тему у cookie на **30 днів**                     |

---

## 🔐 Авторизація через Passport + Session

Стан авторизації зберігається у сесії (cookie `connect.sid` з `httpOnly` + `secure` у production).

> 🛡 **Middleware:** `ensureAuthenticated` — повертає `401` якщо користувач не залогінений

### 🔑 Базові маршрути (LocalStrategy)

| Метод  | Маршрут              | Body                             | Опис                   |
| ------ | -------------------- | -------------------------------- | ---------------------- |
| `POST` | `/api/auth/register` | `email`, `password`, `username`? | Реєстрація + автологін |
| `POST` | `/api/auth/login`    | `email`, `password`              | Логін у сесію          |
| `GET`  | `/api/auth/me`       | —                                | Поточний користувач    |
| `POST` | `/api/auth/logout`   | —                                | Вихід + знищення сесії |

### 🛡 Захищені маршрути

- `/users`, `/articles`, `/db/articles`, `/api/users`, `/api/db/articles` — захищені через `ensureAuthenticated`

### 🔄 Відновлення пароля

| Метод  | Маршрут                     | Body                | Опис                    |
| ------ | --------------------------- | ------------------- | ----------------------- |
| `POST` | `/api/auth/forgot-password` | `email`             | Надсилає лист із лінком |
| `POST` | `/api/auth/reset-password`  | `token`, `password` | Встановлює новий пароль |

> 💡 У dev режимі (без SMTP) лінк відновлення друкується в консоль

---

## 📁 Статичні файли

- 📂 Вся статика віддається з `public/` через `express.static`
- 🖼 `public/favicon.ico` підключений на `/favicon.ico` у всі шаблони

---

### Обробка помилок

| Тип запиту | Формат відповіді         |
| ---------- | ------------------------ |
| `/api/*`   | JSON: `{ error: "..." }` |
| HTML       | Текст помилки            |

---

## 🗂 Структура проєкту

```
📦 project/
├── 📄 server.js              # Точка входу Express
├── 📄 package.json
│
├── 📁 public/                # Статичні файли
│   ├── 🖼 favicon.ico
│   └── 🎨 styles.css
│
├── 📁 views/                 # Шаблони
│   ├── 📁 articles/
│   │   ├── 📄 list.ejs       # Список статей (EJS)
│   │   └── 📄 detail.ejs     # Деталі статті (EJS)
│   └── 📁 users/
│       ├── 📄 list.pug       # Список користувачів (PUG)
│       └── 📄 detail.pug     # Деталі користувача (PUG)
│
└── 📁 src/
    ├── 📁 routes/            # Маршрути
    │   ├── homeRoutes.js
    │   ├── userRoutes.js
    │   ├── articleRoutes.js
    │   ├── dbArticleRoutes.js
    │   ├── apiUserRoutes.js
    │   ├── apiDbArticleRoutes.js
    │   ├── preferencesRoutes.js
    │   └── authRoutes.js
    │
    ├── 📁 controllers/       # Бізнес-логіка
    │   ├── homeController.js
    │   ├── usersController.js
    │   ├── articlesController.js
    │   └── preferencesController.js
    │
    ├── 📁 middlewares/       # Middleware
    │   ├── ensureAuthenticated.js
    │   ├── validateUserData.js
    │   └── errorHandler.js
    │
    ├── 📁 passport/          # Passport конфігурація
    │   └── index.js          # LocalStrategy (email + password)
    │
    ├── 📁 db/                # База даних
    │   └── mongoose.js       # Підключення MongoDB Atlas
    │
    ├── 📁 models/            # Mongoose моделі
    │   └── Article.js
    │
    ├── 📁 services/          # Сервіси
    │   └── mailer.js         # Nodemailer transport
    │
    └── 📁 data/              # In-memory сховища
        └── usersStore.js     # Користувачі + хешування
```
