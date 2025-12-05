# Notification Service (минимальная версия под ТЗ)

Минимальный микросервис для отправки email-уведомлений и логирования действий в БД.

## Функционал

- Эндпоинт `POST /api/v1/notifications/email` — отправка письма на указанный email.
- Сохранение уведомления в таблицу `notifications`.
- Логирование действия в таблицу `audit_log`.
- Архитектура: Controller → Service → Repository (JDBC).

## Технологии

- Java 17
- Spring Boot (Web, JDBC, Mail, Validation)
- PostgreSQL
- Docker / Docker Compose (опционально)

## Быстрый старт (через Docker Compose)

```bash
docker-compose up --build
```

Бэкенд поднимается на `http://localhost:8080`.
