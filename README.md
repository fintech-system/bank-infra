# bank-infra

Локальная инфраструктура для сервисов банка.

## Запуск

```bash
cd local
cp .env.example .env
docker compose -f docker-compose.yml -f docker-compose.db.yml up -d
```

## Что поднимается

| Сервис | Адрес с хоста |
|---|---|
| Kafka (3 брокера, KRaft) | `localhost:19092,localhost:29092,localhost:39092` |
| Kafka UI | http://localhost:8090 |
| postgres-auth | `localhost:5433`, база `auth_db` |
| postgres-account | `localhost:5434`, база `account_db` |
| postgres-transfer | `localhost:5435`, база `transfer_db` |
| postgres-notification | `localhost:5436`, база `notification_db` |
| Redis | `localhost:6379` |

Логины и пароли в `local/.env`. Файл `.env` не коммитится, шаблон лежит в `.env.example`.

## Остановка

```bash
docker compose -f docker-compose.yml -f docker-compose.db.yml down
```

С флагом `-v` удалятся и данные.
