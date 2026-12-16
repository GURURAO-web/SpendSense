# SpendSense — Expense Tracker REST API

![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1.2-6DB33F?logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)
![Maven](https://img.shields.io/badge/Build-Maven-C71A36?logo=apachemaven&logoColor=white)

SpendSense is a layered Spring Boot REST API for recording and managing personal expenses. It supports full CRUD operations, filtering by category, and returns structured JSON error responses through a global exception handler.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [API Reference](#api-reference)
- [Data Model](#data-model)
- [Error Handling](#error-handling)
- [Roadmap](#roadmap)

## Features

- Create, read, update and delete expenses
- Filter expenses by category
- Money handled with `BigDecimal` to avoid floating-point rounding errors
- Clean controller → service → repository layering with a service interface and implementation
- Centralised error handling with a consistent JSON error body (`@RestControllerAdvice`)
- Schema generated automatically by Hibernate

## Tech Stack

| Layer | Technology |
|-------|------------|
| Language | Java 25 |
| Framework | Spring Boot 4.1.2 (Spring Web MVC, Spring Data JPA) |
| Database | MySQL |
| Build tool | Maven (wrapper included) |
| Utilities | Lombok, Spring Boot DevTools |

## Architecture

```
src/main/java/com/vcube/SpendSense
├── controller/    ExpenseController          – REST endpoints
├── service/       ExpenseService (interface)
│                  ExpenseServiceImpl         – business logic
├── repository/    ExpenseRepo                – Spring Data JPA repository
├── model/         Expense                    – JPA entity
├── exception/     ExpenseNotFoundException
│                  ErrorResponse
│                  GlobalExceptionHandler     – maps exceptions to HTTP responses
└── SpendSenseApplication.java
```

## Getting Started

### Prerequisites

- JDK 25
- MySQL 8+ running locally
- Git (Maven is not required; the wrapper is included)

### Installation

```bash
git clone https://github.com/<your-username>/SpendSense.git
cd SpendSense
```

Create the database (tables are created automatically on first run):

```sql
CREATE DATABASE springboot1;
```

Run the application:

```bash
# Linux / macOS
./mvnw spring-boot:run

# Windows
mvnw.cmd spring-boot:run
```

The API is now available at `http://localhost:7777`.

Quick check:

```bash
curl http://localhost:7777/expense/hello
```

## Configuration

Settings live in `src/main/resources/application.properties`:

| Property | Default | Description |
|----------|---------|-------------|
| `server.port` | `7777` | HTTP port |
| `spring.datasource.url` | `jdbc:mysql://localhost:3306/springboot1` | MySQL connection URL |
| `spring.datasource.username` | `root` | Database user |
| `spring.datasource.password` | *(set your own)* | Database password |
| `spring.jpa.hibernate.ddl-auto` | `update` | Auto-create / update tables |
| `spring.jpa.show-sql` | `true` | Log generated SQL |

**Keep credentials out of version control.** Spring Boot lets environment variables override the file, so you can leave secrets out of the repository entirely:

```bash
export SPRING_DATASOURCE_USERNAME=your_user
export SPRING_DATASOURCE_PASSWORD=your_password
./mvnw spring-boot:run
```

## API Reference

Base path: `/expense`

| Method | Endpoint | Description | Success |
|--------|----------|-------------|---------|
| `GET` | `/expense/hello` | Health / sanity check | `200` |
| `POST` | `/expense/crExp` | Create an expense | `201` |
| `GET` | `/expense/getExpenses` | List all expenses | `200` |
| `GET` | `/expense/getExpense/{id}` | Get one expense by id | `200` |
| `PUT` | `/expense/updateExp/{id}` | Update an expense | `200` |
| `DELETE` | `/expense/delExp/{id}` | Delete an expense | `200` |
| `GET` | `/expense/getExpByCat/{category}` | List expenses in a category | `200` |

### Examples

**Create an expense**

```bash
curl -X POST http://localhost:7777/expense/crExp \
  -H "Content-Type: application/json" \
  -d '{
        "title": "Groceries",
        "amount": 1250.50,
        "category": "Food",
        "expenseDate": "2026-12-10",
        "paymentMode": "UPI"
      }'
```

Response (`201 Created`):

```json
{
  "id": 1,
  "title": "Groceries",
  "amount": 1250.50,
  "category": "Food",
  "expenseDate": "2026-12-10",
  "paymentMode": "UPI"
}
```

**Filter by category**

```bash
curl http://localhost:7777/expense/getExpByCat/Food
```

**Update an expense**

```bash
curl -X PUT http://localhost:7777/expense/updateExp/1 \
  -H "Content-Type: application/json" \
  -d '{
        "title": "Groceries (weekly)",
        "amount": 1400.00,
        "category": "Food",
        "expenseDate": "2026-12-10",
        "paymentMode": "Card"
      }'
```

## Data Model

Table: `expense73`

| Field | Type | Notes |
|-------|------|-------|
| `id` | `Long` | Primary key, auto-increment |
| `title` | `String` | Short description |
| `amount` | `BigDecimal` | Expense amount |
| `category` | `String` | e.g. Food, Travel, Bills |
| `expenseDate` | `LocalDate` | ISO format `yyyy-MM-dd` |
| `paymentMode` | `String` | e.g. Cash, UPI, Card |

## Error Handling

Requesting an expense that does not exist returns `404 Not Found` with a structured body:

```json
{
  "timestamp": "2026-12-16T10:15:30.123",
  "status": 404,
  "error": "Not Found",
  "message": "Expense Not Found with id 42",
  "path": "/expense/getExpense/42"
}
```

## Roadmap

- Input validation with Jakarta Bean Validation (`@NotNull`, `@Positive`)
- Date-range filtering and monthly / category summaries
- Pagination and sorting for the list endpoint
- DTOs to decouple the API from the entity
- OpenAPI / Swagger documentation
- Unit and integration tests

## Author

Built by **<your-name>** — [GitHub](https://github.com/<your-username>)
