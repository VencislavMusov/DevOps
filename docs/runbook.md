# Runbook

## Start locally / Локално стартиране

    python -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt
    uvicorn app.main:app --host 0.0.0.0 --port 8000

## Стартиране с Docker

Изграждане на образа:

    docker build -t notes-api:0.3.0 .

Стартиране на контейнера във фонов режим на порт 8000:

    docker run -d --name notes-api -p 8000:8000 notes-api:0.3.0

Преглед на логовете и статуса (проверка за healthy):

    docker logs -f notes-api
    docker inspect --format "{{.State.Health.Status}}" notes-api

Спиране и премахване на контейнера:

    docker stop notes-api
    docker rm notes-api

## Стартиране с Compose

Подготовка на променливите на средата:

    cp .env.example .env

Изграждане и стартиране на приложението заедно с базата данни PostgreSQL:

    docker compose up -d --build

Проверка на статуса и логовете на услугите:

    docker compose ps
    docker compose logs -f app

Стартиране с допълнителен профил `tools` (Adminer на порт 8081):

    docker compose --profile tools up -d

Спиране на услугите:

    docker compose down
    docker compose down -v

**Разлика между `docker compose down` и `docker compose down -v`:**
- `docker compose down` спира и премахва контейнерите и мрежата на проекта, но **запазва** именувания volume (`pgdata`), така че бележките в PostgreSQL остават при следващо стартиране.
- `docker compose down -v` премахва контейнерите, мрежата **и именуваните volumes**, което изтрива всички записани данни в базата данни.

## Check that it works / Проверка, че работи

    curl -i http://localhost:8000/ready

## Run the tests / Тестовеpytest
    ruff check .

## When something breaks / Когато нещо се счупи

    docker compose logs --tail 50 app db
    docker compose ps
