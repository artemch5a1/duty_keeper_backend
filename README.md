# DutyKeeper

![Status](https://img.shields.io/badge/status-in%20development-yellow)
![.NET](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-336791?logo=postgresql)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-3.x-FF6600?logo=rabbitmq)
![JWT](https://img.shields.io/badge/JWT-auth-black)

Система контроля и распределения графика дежурств в общежитии.

---

## Технологии

- **.NET 10** — бэкенд
- **PostgreSQL** — БД
- **RabbitMQ** — обмен сообщениями между сервисами
- **JWT** — аутентификация

---

## Микросервисы

| Сервис | Назначение |
|--------|------------|
| **DutyKeeper.Identity** | Регистрация, аутентификация, выдача JWT |
| **DutyKeeper.Core** | График дежурств, распределение, бизнес-логика |

---

## Требования для разработки

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- [Docker](https://www.docker.com/) и Docker Compose
- [PostgreSQL](https://www.postgresql.org/) (или через Docker)
- [RabbitMQ](https://www.rabbitmq.com/) (или через Docker)

---

## Быстрый старт

```bash
# Запуск инфраструктуры (PostgreSQL, RabbitMQ)
docker-compose up -d

# Запуск сервисов (после появления кода)
# dotnet run --project src/DutyKeeper.Identity
# dotnet run --project src/DutyKeeper.Core
```

> Конфигурация `docker-compose` будет добавлена в рамках разработки.

---

## Структура проекта

```
duty_keeper_backend/
├── src/
│   ├── DutyKeeper.Identity/    # Сервис аутентификации
│   └── DutyKeeper.Core/        # Основной сервис (график дежурств)
├── docker-compose.yml          # Инфраструктура (PostgreSQL, RabbitMQ)
└── README.md
```
