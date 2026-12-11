# FILM!

FILM! — учебный сервис бронирования билетов в кино. Зритель выбирает фильм, сеанс и места в зале. При оформлении заказа API проверяет, свободны ли выбранные места.

Готовая версия на React, NestJS и PostgreSQL 16 находится в ветке `deploy`. Доступ к расписанию и занятым местам реализован через TypeORM. Для локального запуска есть Docker Compose и SQL-скрипты с фильмами и сеансами.

[Готовая версия](https://github.com/Khodarevskii/film-react-nest/tree/deploy) · [Запуск через Docker Compose](https://github.com/Khodarevskii/film-react-nest/blob/deploy/README.md#запуск-через-docker-compose) · [Проверка мест в коде API](https://github.com/Khodarevskii/film-react-nest/blob/deploy/backend/src/repository/films.repository.ts)

## Структура ветки `main`

```
backend/    # NestJS + Mongoose (MongoDB)
frontend/   # React + Vite + TypeScript
```

## Стек

- **Бэкенд:** NestJS, Mongoose, dotenv, REST API
- **Фронтенд:** React, TypeScript, Vite, Storybook
- **БД:** MongoDB

## Запуск версии на MongoDB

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
