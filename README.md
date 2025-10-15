# GoalTracker API

> Персональная система отслеживания целей с умной аналитикой и уведомлениями

[![.NET](https://img.shields.io/badge/.NET-8.0-purple.svg)](https://dotnet.microsoft.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-13+-blue.svg)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-20.10+-blue.svg)](https://www.docker.com/)

## 📋 Описание

GoalTracker API — это современное REST API для управления личными целями и задачами с акцентом на чистую архитектуру, принципы SOLID и современные практики разработки.

### ✨ Ключевые особенности

- **🎯 Управление целями**: Создание, отслеживание и анализ прогресса по целям
- **📊 Умная аналитика**: Автоматический анализ паттернов выполнения и рекомендации
- **🔔 Система уведомлений**: Напоминания и мотивационные сообщения через RabbitMQ
- **🏆 Геймификация**: Система достижений и мотивационных механизмов
- **🔐 Безопасность**: JWT аутентификация + OAuth интеграция
- **📱 RESTful API**: Полноценное API с документацией Swagger

## 🛠 Технологический стек

### Backend
- **C# .NET 8** - основной фреймворк
- **ASP.NET Core** - веб API
- **Entity Framework Core** - ORM для работы с БД
- **PostgreSQL** - основная база данных
- **RabbitMQ** - очереди сообщений и уведомления

### Аутентификация и безопасность
- **JWT** - токены доступа
- **OAuth 2.0** - внешняя аутентификация (Google/GitHub)
- **ASP.NET Identity** - управление пользователями

### DevOps и инфраструктура
- **Docker** - контейнеризация
- **Docker Compose** - оркестрация сервисов
- **Git** - система контроля версий

### Архитектурные принципы
- **Clean Architecture** - четкое разделение слоев
- **SOLID** - принципы объектно-ориентированного дизайна
- **DDD** - Domain Driven Design подходы
- **Dependency Injection** - инверсия зависимостей

## 🏗 Архитектура проекта

```
src/
├── GoalTracker.Domain/          # Доменные сущности и бизнес-логика
│   ├── Entities/                # Основные сущности (Goal, User, Progress)
│   ├── Interfaces/              # Интерфейсы репозиториев
│   └── ValueObjects/            # Объекты-значения
├── GoalTracker.Application/     # Бизнес-логика приложения
│   ├── Services/                # Сервисы приложения
│   ├── DTOs/                    # Объекты передачи данных
│   └── Interfaces/              # Интерфейсы сервисов
├── GoalTracker.Infrastructure/  # Внешние зависимости
│   ├── Data/                    # Entity Framework, репозитории
│   ├── Messaging/               # RabbitMQ сервисы
│   └── Services/                # Внешние сервисы
└── GoalTracker.API/            # Точка входа приложения
    ├── Controllers/             # REST контроллеры
    ├── Middleware/              # Пользовательские middleware
    └── Configuration/           # Настройки DI и конфигурации
```

## 🚀 Быстрый старт

### Предварительные требования
- [.NET 8 SDK](https://dotnet.microsoft.com/download)
- [Docker](https://www.docker.com/get-started) и Docker Compose
- [Git](https://git-scm.com/downloads)

### Установка и запуск

1. **Клонирование репозитория**
   ```bash
   git clone https://github.com/yourusername/GoalTracker-API.git
   cd GoalTracker-API
   ```

2. **Запуск через Docker Compose**
   ```bash
   docker-compose up -d
   ```

3. **Применение миграций БД**
   ```bash
   dotnet ef database update
   ```

4. **Открытие API документации**
   Перейдите в браузере: `http://localhost:5000/swagger`

## 📚 API Документация

### Основные эндпоинты

#### Аутентификация
- `POST /api/auth/register` - Регистрация пользователя
- `POST /api/auth/login` - Вход в систему
- `POST /api/auth/oauth/{provider}` - OAuth аутентификация

#### Цели
- `GET /api/goals` - Список целей пользователя
- `POST /api/goals` - Создание новой цели
- `PUT /api/goals/{id}` - Обновление цели
- `DELETE /api/goals/{id}` - Удаление цели

#### Прогресс
- `POST /api/goals/{id}/progress` - Отметка прогресса
- `GET /api/goals/{id}/analytics` - Аналитика по цели

Полная документация доступна в Swagger UI: `/swagger`

## 🧪 Тестирование

```bash
# Запуск всех тестов
dotnet test

# Запуск с покрытием кода
dotnet test --collect:"XPlat Code Coverage"
```

## 🚀 Развертывание

### Docker
```bash
# Сборка образа
docker build -t goaltracker-api .

# Запуск контейнера
docker run -p 5000:80 goaltracker-api
```

## 🤝 Вклад в проект

### Правила коммитов
Проект использует [Conventional Commits](https://www.conventionalcommits.org/):
- `feat:` - новая функциональность
- `fix:` - исправление ошибки
- `docs:` - изменения в документации
- `refactor:` - рефакторинг кода
- `test:` - добавление тестов
- `chore:` - вспомогательные задачи

Примеры:
```bash
git commit -m "feat(goals): add goal creation endpoint"
git commit -m "fix(auth): resolve JWT token expiration issue"
git commit -m "docs(readme): update installation instructions"
```

## 📊 Статус разработки

Проект находится в активной разработке.

- [x] Инициализация репозитория
- [ ] Настройка базовой структуры проекта
- [ ] Реализация доменных моделей
- [ ] Настройка Entity Framework и PostgreSQL
- [ ] Реализация JWT аутентификации
- [ ] Интеграция OAuth
- [ ] REST API эндпоинты
- [ ] Интеграция RabbitMQ
- [ ] Система уведомлений
- [ ] Docker конфигурация
- [ ] Тесты
- [ ] Документация API

## 👤 Автор

**Ваше Имя**
- GitHub: [@Viktoria-Mlechko](https://github.com/Viktoria-Mlechko)
---

⭐ **Если проект был полезен, поставьте звездочку!** ⭐