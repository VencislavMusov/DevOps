# 0004. Преминаване към PostgreSQL с Docker Compose

**Status / Статус:** Accepted (заменя [0002](0002-database-for-lab-4.md))

## Context / Контекст

В ADR 0002 временно беше избран SQLite за самостоятелно локално стартиране. При оркестрацията на услугата с Docker Compose в Упражнение 4 приложението трябва да запазва състоянието си между рестарти на контейнерите и да работи в реалистична многоконтейнерна среда.

## Decision / Решение

Избираме **PostgreSQL (`postgres:17-alpine`)** като основна база данни в `compose.yaml`, конфигурирана чрез `DATABASE_URL` и защитени променливи в `.env`, с именуван volume (`pgdata`) и `healthcheck` (`pg_isready`), преди стартирането на услугата `app`.

## Consequences / Последствия

- Данните оцеляват при спиране и повторно стартиране на контейнерите (`docker compose down` / `up`).
- Услугата `app` изчаква базата данни да стане `healthy` чрез `depends_on: condition: service_healthy`.
- Локалната разработка изисква копиране на `.env.example` в `.env`.
