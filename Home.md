# DepositOne Wiki

**DepositOne** is a full-stack application for bank staff to manage depositors, deposits, and contracts, analyze portfolios, report on cash flow, and schedule repayments.

Author: Bogdan Vitriak, group OKBI-204B, Moscow Technology Institute.

## Navigation

- [Getting started](Getting-Started) – Set up and run the application.
- [Project overview](Annotation) – Read about the problem and the project.
- [Requirements](Requirements) – See how the application meets the assignment requirements.
- [Architecture](Architecture) – Explore services, layers, routing, and replication.
- [Database](Database) – Review the schema, normalization, indexes, and replication.
- [API reference](API-Reference) – Browse the application endpoints.
- [User guide](User-Guide) – Learn the interface and its workflows.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | HTML, CSS, TypeScript, Highcharts |
| Core service | Python, FastAPI (business logic) |
| Supporting service | Python, Flask (API gateway, reports, authentication) |
| Database | PostgreSQL 18 with primary–replica replication |
| Authentication | JWT (HS256) |
| Data access | SQL via psycopg |
| Infrastructure | Docker, Docker Compose, Nginx |

## Features

- Staff registration and sign-in with JWT authentication.
- Create, read, update, and delete depositors, deposits, and contracts.
- Database-level search, filtering, sorting, and pagination.
- Automatic calculation of deposit terms, accrued interest, and total interest.
- Amount conversion to USD, EUR, or RUB.
- Analytics dashboard at `/dashboard` with Highcharts.
- Cash flow and depositor returns reports.
- Repayment plans with schedules and priorities.
- User profiles at `/<username>` with JWT renewal.
- Public project information at `/about` (HTML) and `/api/about` (JSON), plus a hashing endpoint at `/api/hash/{str}`.
- Fallback responses when the database or a service is unavailable.

The interface design is available in Figma Community. [DepositOne in Figma](https://www.figma.com/community/file/1683550893869879528)
