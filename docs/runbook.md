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

## Check that it works / Проверка, че работи

    curl -i http://localhost:8000/health

## Run the tests / Тестове

    pytest
    ruff check .

## When something breaks / Когато нещо се счупи

    docker logs --tail 50 notes-api
    docker ps -a
