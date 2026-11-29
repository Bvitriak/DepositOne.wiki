# Getting Started

Use Docker Compose to build and run the full application locally.

## 1. Install Docker

Install Docker and Docker Compose. Docker Desktop includes both and must be running if you use it. Check the installed versions.

```bash
docker --version
docker compose version
```

## 2. Clone the repository

```bash
git clone https://github.com/Bvitriak/DepositOne.git
cd DepositOne
```

## 3. Create the environment file

```bash
cp .env.example .env
```

Compose uses this file to configure PostgreSQL and the application services.

## 4. Configure the environment

Replace every `change-me` value in `.env` with a local value. See [Environment variables](#environment-variables) for each setting.

```dotenv
POSTGRES_DB=depositone
POSTGRES_USER=depositone
POSTGRES_PASSWORD=<local database password>
REPLICATION_PASSWORD=<local replication password>
JWT_SECRET=<generated signing secret>
```

Generate a random value for `JWT_SECRET` with this command.

```bash
openssl rand -hex 32
```

## 5. Build and start

```bash
docker compose up --build
```

On the first run, Compose builds the images, starts the primary database, and loads the schema and sample data from `init.sql` and `seed.sql`. The replica takes a base backup with `pg_basebackup` and starts in standby mode. Allow one to two minutes and watch the logs until the services are ready.

## 6. Open the application

Open `http://localhost:8080`, create an account, and sign in.

## Environment variables

Use [.env.example](https://github.com/Bvitriak/DepositOne/blob/main/.env.example) as the template for `.env`.

| Variable | Purpose |
| --- | --- |
| POSTGRES_DB | Database name |
| POSTGRES_USER | Database user |
| POSTGRES_PASSWORD | Database user password |
| REPLICATION_PASSWORD | Replication role password |
| JWT_SECRET | JWT signing secret shared by the services |

## Ports

| Service | Host port | Purpose |
| --- | --- | --- |
| frontend (Nginx) | 8080 | Web UI and API gateway |
| core (FastAPI) | 8002 | Business logic |
| supporting (Flask) | 8001 | Supporting service |
| db (primary) | 5432 | Primary database |
| db_replica (standby) | 5433 | Read-only replica |

## Seed data

On first startup, [database/seed.sql](https://github.com/Bvitriak/DepositOne/blob/main/database/seed.sql) adds an `admin` user (`admin@depositone.com`) with a bcrypt password hash, five depositors, six deposits, and three contracts. Register your own account to sign in.

## Useful commands

```bash
docker compose up --build -d   # Start in the background
docker compose ps              # Show container status
docker compose logs -f         # Follow service logs
docker compose down            # Stop the stack
docker compose down -v         # Stop the stack and delete its database volumes
```

## Verify replication

```bash
# Check active replication connections on the primary
docker compose exec db psql -U depositone -d depositone -c "SELECT client_addr, state FROM pg_stat_replication;"

# Check that the replica is in recovery mode
docker compose exec db_replica psql -U depositone -d depositone -c "SELECT pg_is_in_recovery();"
```
