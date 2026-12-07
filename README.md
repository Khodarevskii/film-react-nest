# FILM!

Fullstack-сервис о кино: React-фронтенд и NestJS-бэкенд с MongoDB. Учебный fullstack-проект с REST API, коллекцией Postman и Docker-вариантом развёртывания.

## Структура

```
backend/    # NestJS + Mongoose (MongoDB)
frontend/   # React + Vite + TypeScript
```

## Стек

- **Бэкенд:** NestJS, Mongoose, dotenv, REST API
- **Фронтенд:** React, TypeScript, Vite, Storybook
- **БД:** MongoDB
- Docker-развёртывание — в ветке `feat/docker`

## Запуск

### 1. MongoDB

Установите MongoDB локально или поднимите в Docker. Накатите начальные данные из `backend/test/mongodb_initial_stub.json` (например, через `mongoimport`).

### 2. Бэкенд

```bash
cd backend
npm ci
cp .env.example .env   # DATABASE_DRIVER=mongodb, DATABASE_URL=mongodb://127.0.0.1:27017/practicum
npm run start:debug
```

### 3. Фронтенд

```bash
cd frontend
npm ci
npm run dev            # Vite-дев-сервер
```

Для проверки API используйте коллекцию `film.postman.json` (Postman) или `curl`.
