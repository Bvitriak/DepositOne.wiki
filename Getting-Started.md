# Быстрый старт

Пошаговая настройка от нуля до первого запуска. Всё поднимается через Docker Compose.

## 1. Установите Docker

Нужны Docker и Docker Compose (входит в Docker Desktop). Docker Desktop должен быть запущен. Проверка версий:

```bash
docker --version
docker compose version
```

## 2. Получите проект

```bash
git clone https://github.com/Bvitriak/DepositOne.git
cd DepositOne
```

## 3. Создайте файл .env

```bash
cp .env.example .env
```

Файл `.env` обязателен: без него база не пройдёт проверку здоровья и сервисы не стартуют.

## 4. Заполните .env

Откройте `.env` и замените все значения `change-me` на свои. Пример:

```
POSTGRES_DB=depositone
POSTGRES_USER=depositone
POSTGRES_PASSWORD=StrongPass123
REPLICATION_PASSWORD=StrongReplica123
JWT_SECRET=6f1c2b9a4e7d0f3a8c5b1e9d2a4f6c8b
```

`JWT_SECRET` должен быть длинной случайной строкой. Сгенерировать можно так:

```bash
openssl rand -hex 32
```

## 5. Соберите и запустите

```bash
docker compose up --build
```

При первом запуске собираются образы, стартует Master, создаётся схема и тестовые данные (`init.sql`, `seed.sql`), затем реплика делает базовую копию через `pg_basebackup` и поднимается как standby. Это занимает 1-2 минуты.

## 6. Откройте приложение

Перейдите на `http://localhost:8080`, зарегистрируйте аккаунт на странице регистрации и войдите.

## Переменные окружения

| Переменная | Назначение |
| --- | --- |
| POSTGRES_DB | Имя базы данных |
| POSTGRES_USER | Пользователь базы |
| POSTGRES_PASSWORD | Пароль пользователя базы |
| REPLICATION_PASSWORD | Пароль роли репликации |
| JWT_SECRET | Секрет для подписи JWT (общий для сервисов) |

## Порты

| Сервис | Внешний порт | Назначение |
| --- | --- | --- |
| frontend (Nginx) | 8080 | Веб-интерфейс и шлюз API |
| core (FastAPI) | 8002 | Сервис бизнес-логики |
| supporting (Flask) | 8001 | Вспомогательный сервис |
| db (Master) | 5432 | Основная база данных |
| db_replica (Slave) | 5433 | Реплика только для чтения |

## Начальные данные

При первом запуске база наполняется тестовыми данными из `database/seed.sql`: пользователь `admin` (email `admin@depositone.com`, пароль хранится как bcrypt хеш), 5 вкладчиков, 6 вкладов и 3 договора. Для входа зарегистрируйте свой аккаунт.

## Полезные команды

```bash
docker compose up --build -d   # запуск в фоне
docker compose ps              # статус контейнеров
docker compose logs -f         # логи всех сервисов
docker compose down            # остановка
docker compose down -v         # остановка с полной очисткой данных БД
```

## Проверка репликации

```bash
# на Master: активные подключения репликации
docker compose exec db psql -U depositone -d depositone -c "SELECT client_addr, state FROM pg_stat_replication;"

# на реплике: true означает режим только для чтения
docker compose exec db_replica psql -U depositone -d depositone -c "SELECT pg_is_in_recovery();"
```