# 📚 Book Library API

REST API для управления библиотекой книг с системой аутентификации и авторизации.

## 🎯 Возможности

- ✅ Регистрация и авторизация пользователей (JWT)
- ✅ Управление книгами (CRUD операции)
- ✅ Система отзывов и рейтингов
- ✅ Административная панель
- ✅ Фильтрация книг по жанру, автору и году
- ✅ Контроль доступа на основе ролей

## 🚀 Быстрый старт

### Установка зависимостей

```bash
npm install
```

### Запуск сервера

```bash
# Режим разработки (с автоперезагрузкой)
npm run dev

# Продакшн режим
npm start
```

Сервер запустится на `http://localhost:3000`

## 👥 Тестовые учетные данные

После первого запуска автоматически создаются:

**Администратор:**
- Email: `admin@library.com`
- Пароль: `qwerty123`

**Пользователь:**
- Email: `user@library.com`
- Пароль: `qwerty123`

## 📊 База данных

В базе данных автоматически создаются:
- ✅ 2 пользователя (admin и user)
- ✅ 5 книг
- ✅ 5 отзывов

## 🗂️ Структура проекта

```
.
├── src/
│   ├── config/
│   │   └── database.js       # Конфигурация БД
│   ├── middleware/
│   │   └── auth.js           # Middleware авторизации
│   ├── routes/
│   │   ├── auth.js           # Роуты аутентификации
│   │   ├── books.js          # Роуты книг
│   │   ├── reviews.js        # Роуты отзывов
│   │   └── admin.js          # Роуты администратора
│   ├── utils/
│   │   └── seed.js           # Заполнение БД
│   └── index.js              # Точка входа
├── bruno-collection/         # Bruno API коллекция
├── library.db                # SQLite база данных
├── .env                      # Переменные окружения
└── package.json
```

## 📡 API Endpoints

### 🔐 Аутентификация (`/api/auth`)

| Метод | Endpoint | Описание | Доступ |
|-------|----------|----------|--------|
| POST | `/register` | Регистрация | Публичный |
| POST | `/login` | Вход | Публичный |
| GET | `/profile` | Профиль пользователя | Авторизованный |

### 📚 Книги (`/api/books`)

| Метод | Endpoint | Описание | Доступ |
|-------|----------|----------|--------|
| GET | `/` | Список книг | Публичный |
| GET | `/:id` | Книга по ID | Публичный |
| POST | `/` | Создать книгу | Авторизованный |
| PUT | `/:id` | Обновить книгу | Автор/Админ |
| DELETE | `/:id` | Удалить книгу | Автор/Админ |

### ⭐ Отзывы (`/api`)

| Метод | Endpoint | Описание | Доступ |
|-------|----------|----------|--------|
| POST | `/books/:id/reviews` | Добавить отзыв | Авторизованный |
| GET | `/books/:id/reviews` | Список отзывов | Публичный |
| DELETE | `/reviews/:id` | Удалить отзыв | Автор/Админ |

### 👑 Администрирование (`/api/admin`)

| Метод | Endpoint | Описание | Доступ |
|-------|----------|----------|--------|
| GET | `/users` | Список пользователей | Только админ |
| DELETE | `/users/:id` | Удалить пользователя | Только админ |
| GET | `/stats` | Статистика | Только админ |

## 🔑 Аутентификация

API использует JWT токены. После успешного входа вы получите токен:

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": { ... }
}
```

Используйте токен в заголовке запросов:

```
Authorization: Bearer <ваш_токен>
```

## 📝 Примеры запросов

### Регистрация

```bash
POST /api/auth/register
Content-Type: application/json

{
  "username": "newuser",
  "email": "newuser@example.com",
  "password": "password123"
}
```

### Вход

```bash
POST /api/auth/login
Content-Type: application/json

{
  "email": "user@library.com",
  "password": "qwerty123"
}
```

### Создание книги

```bash
POST /api/books
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "Новая книга",
  "author": "Автор",
  "year": 2024,
  "genre": "Фантастика",
  "description": "Описание"
}
```

### Добавление отзыва

```bash
POST /api/books/1/reviews
Authorization: Bearer <token>
Content-Type: application/json

{
  "rating": 5,
  "comment": "Отличная книга!"
}
```

### Фильтрация книг

```bash
GET /api/books?genre=Фантастика&author=Оруэлл&year=1949
```

## 🧪 Тестирование с Bruno

В проекте включена полная коллекция Bruno для тестирования API.

### Установка Bruno

Скачайте Bruno с [официального сайта](https://www.usebruno.com/)

### Использование коллекции

1. Откройте Bruno
2. Выберите "Open Collection"
3. Укажите папку `bruno-collection`
4. Используйте окружение "Local"

### Порядок тестирования

1. **Login Admin** - войдите как администратор (токен сохранится автоматически)
2. **Login User** - войдите как пользователь (токен сохранится автоматически)
3. Тестируйте остальные эндпоинты

## 🛡️ Безопасность

- Пароли хэшируются с использованием bcrypt
- JWT токены с истечением через 24 часа
- Проверка прав доступа на уровне middleware
- Валидация входных данных
- Защита от SQL-инъекций (prepared statements)
- Внешние ключи и каскадное удаление

## 🗄️ Модель данных

### User (Пользователь)
```
id          INTEGER PRIMARY KEY
username    TEXT NOT NULL
email       TEXT UNIQUE NOT NULL
password    TEXT NOT NULL (хэшированный)
role        TEXT NOT NULL (user/admin)
createdAt   DATETIME
```

### Book (Книга)
```
id          INTEGER PRIMARY KEY
title       TEXT NOT NULL
author      TEXT NOT NULL
year        INTEGER NOT NULL
genre       TEXT NOT NULL
description TEXT
createdBy   INTEGER (FK → users.id)
createdAt   DATETIME
```

### Review (Отзыв)
```
id          INTEGER PRIMARY KEY
bookId      INTEGER (FK → books.id)
userId      INTEGER (FK → users.id)
rating      INTEGER (1-5)
comment     TEXT NOT NULL
createdAt   DATETIME
UNIQUE(bookId, userId)
```

## 🔧 Технологии

- **Node.js** - Runtime окружение
- **Express** - Web фреймворк
- **better-sqlite3** - SQLite база данных
- **jsonwebtoken** - JWT аутентификация
- **bcryptjs** - Хэширование паролей
- **dotenv** - Управление переменными окружения

## 📄 Лицензия

ISC
