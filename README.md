# Habit Tracker

Трекер привычек с аккаунтами. Пользователь заводит привычки, каждый день отмечает выполненные и видит, сколько дней подряд держится.

[![Maintainability](https://qlty.sh/gh/jsuahanaizghsjaka/projects/p.m.02/maintainability.svg)](https://qlty.sh/gh/jsuahanaizghsjaka/projects/p.m.02)

**[Открыть сайт](https://habit-tracker-7h5j.onrender.com)** · тестовый вход: `demo@mail.ru`, пароль `demo123456`

Сайт на бесплатном тарифе Render, поэтому первый запрос может занять до минуты.

![Список привычек с сериями дней](docs/main.png)

## Что умеет

- Регистрация и вход, у каждого пользователя свои данные.
- Добавление и удаление привычек, отметка за сегодня.
- Серия дней подряд. Она считается на сервере по истории отметок и не сбрасывается, пока сегодняшний день не закончился.

![Демонстрация работы](demo.gif)

## Технологии

| Часть | Что используется |
|---|---|
| Интерфейс | React, Vite |
| Сервер | Node.js, Express |
| База данных | PostgreSQL (Neon), Prisma |
| Вход | JWT, пароли хранятся в виде хеша bcrypt |
| Хостинг | Render |

## API

Все маршруты привычек требуют заголовок `Authorization: Bearer <токен>`.

| Метод | Адрес | Что делает |
|---|---|---|
| POST | `/api/auth/register` | регистрация |
| POST | `/api/auth/login` | вход |
| GET | `/api/habits` | список привычек с сериями |
| POST | `/api/habits` | новая привычка |
| PATCH | `/api/habits/:id/toggle` | отметить или снять отметку за сегодня |
| DELETE | `/api/habits/:id` | удалить привычку |
| GET | `/api/health` | проверка, что сервер работает |

## Запуск

Нужны Node.js и база PostgreSQL, подойдёт бесплатная на [neon.tech](https://neon.tech).

Сервер, <http://localhost:4000>:

```bash
cd server
npm install
cp .env.example .env     # впишите DATABASE_URL и JWT_SECRET
npx prisma migrate dev
npm run dev
```

Сайт, <http://localhost:5173>, во втором терминале:

```bash
cd client
npm install
npm run dev
```

## Структура

```text
client          React-приложение
server/src      Express API: вход, привычки, проверка токена
server/prisma   схема базы и миграции
```

Идея выросла из учебного [Todo List](https://github.com/dwyl/javascript-todo-list-tutorial). Я добавил сервер, базу данных, аккаунты, отметки по дням и серии.
