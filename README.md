# DutyKeeper

![Status](https://img.shields.io/badge/status-in%20development-yellow)
![.NET](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?logo=postgresql)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-3.x-FF6600?logo=rabbitmq)
![JWT](https://img.shields.io/badge/JWT-auth-black)

Система контроля и распределения графика дежурств в общежитии.

**Текущий статус:** создана структура репозитория, два ASP.NET Core Web API (шаблон с контроллерами), Docker и docker-compose для запуска сервисов.

---

## Технологии

- **.NET 10** — бэкенд
- **PostgreSQL** — БД
- **RabbitMQ** — обмен сообщениями между сервисами
- **JWT** — аутентификация (к реализации)

---

## Микросервисы

| Сервис | Решение | Назначение |
|--------|---------|------------|
| **DutyKeeper.Identity.API** | DutyKeeper.Identity | Регистрация, аутентификация, выдача JWT |
| **DutyKeeper.Core.API** | DutyKeeper.Core | График дежурств, распределение, бизнес-логика |

---

## Требования для разработки

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- [Docker](https://www.docker.com/) и Docker Compose

---

## Быстрый старт

**Локальный запуск (без Docker):**

```bash
# Identity API (порт 5153)
dotnet run --project src/DutyKeeper.Identity/DutyKeeper.Identity.API/DutyKeeper.Identity.API.csproj

# Core API (порт 5069) — в отдельном терминале
dotnet run --project src/DutyKeeper.Core/DutyKeeper.Core.API/DutyKeeper.Core.API.csproj
```

**Запуск через Docker Compose** (из папки `infrastructure/`):

```bash
cd infrastructure

# Только Identity + PostgreSQL + RabbitMQ
docker compose -f docker-compose.identity.yml up -d

# Только Core + PostgreSQL + RabbitMQ
docker compose -f docker-compose.core.yml up -d

# Вся система (оба API + PostgreSQL + RabbitMQ)
docker compose up -d
```

| Compose-файл | Сервисы | Порты API |
|--------------|---------|-----------|
| `docker-compose.identity.yml` | Identity API, PostgreSQL, RabbitMQ | 5153 |
| `docker-compose.core.yml` | Core API, PostgreSQL, RabbitMQ | 5069 |
| `docker-compose.yml` | Оба API, PostgreSQL, RabbitMQ | 5153, 5069 |

---

## Структура проекта

Папки `DutyKeeper.Identity` и `DutyKeeper.Core` — это **решения** (solution): в каждой лежит `.slnx` и проекты-модули. Структура задумана под Clean Architecture (позже добавятся Domain, Application, Infrastructure и т.д.).

```
duty_keeper_backend/
├── src/
│   ├── DutyKeeper.Identity/              # Решение: сервис аутентификации
│   │   ├── DutyKeeper.Identity.slnx
│   │   └── DutyKeeper.Identity.API/        # API-проект (точка входа)
│   │       ├── DutyKeeper.Identity.API.csproj
│   │       ├── Controllers/
│   │       ├── Dockerfile
│   │       └── ...
│   └── DutyKeeper.Core/                    # Решение: основной сервис (график дежурств)
│       ├── DutyKeeper.Core.slnx
│       └── DutyKeeper.Core.API/           # API-проект (точка входа)
│           ├── DutyKeeper.Core.API.csproj
│           ├── Controllers/
│           ├── Dockerfile
│           └── ...
├── infrastructure/
│   ├── docker-compose.yml           # Вся система
│   ├── docker-compose.identity.yml  # Только Identity
│   └── docker-compose.core.yml     # Только Core
└── README.md
```
