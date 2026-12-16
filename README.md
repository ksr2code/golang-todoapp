# 📋 ToDo List — Technical Specification

> Development of a full REST API application for task management with users and analytics support.

---

## 🛠 Technology Stack

| Category | Technology |
|---|---|
| Version control | Git |
| Programming language | Golang |
| API | REST API |
| Database | PostgreSQL |
| Migrations | Database Migrations |
| Configuration | Environment variables |
| Monitoring | Logging |
| Build | Makefile |
| Containerization | Docker + Docker Compose |

---

## 🏗 Middleware Architecture

> Incoming HTTP requests pass through a layered middleware chain (from outermost to innermost) before reaching the target handler.

```mermaid
flowchart LR
    Req(("Incoming<br/>Request")) --> RequestID

    subgraph RequestID ["1.RequestID"]
        direction LR
        subgraph Logger ["2.Logger"]
            direction LR
            subgraph Panic ["3.Panic"]
                direction LR
                subgraph Trace ["4.Trace"]
                    direction LR
                    Handler(("5.CreateUser"))
                end
            end
        end
    end

    style Req fill:transparent,stroke:#94a3b8,stroke-dasharray:5 5
    style Handler fill:transparent,stroke:#38bdf8,stroke-width:2px

    style RequestID fill:transparent,rx:20,ry:20,stroke:#a855f7,stroke-dasharray:5 5
    style Logger fill:transparent,rx:20,ry:20,stroke:#eab308,stroke-dasharray:5 5
    style Panic fill:transparent,rx:20,ry:20,stroke:#ef4444,stroke-dasharray:5 5
    style Trace fill:transparent,rx:20,ry:20,stroke:#22c55e,stroke-dasharray:5 5
```


| Order | Layer | Purpose |
| :--- | :--- | :--- |
| 1 | `RequestID` | Assigns/propagates a unique identifier for each request |
| 2 | `Logger` | Logs incoming request and outgoing response details |
| 3 | `Panic` | Recovers from unexpected panics to prevent server crashes |
| 4 | `Trace` | Records distributed tracing spans for performance monitoring |
| 5 | `Handler` | Executes business logic (e.g., `CreateUser`) |

---

## ✨ Functional Requirements

### 1. 👤 User Management

> CRUD REST API for working with users. Authentication and authorization are **not required**.

#### Available Operations

| Operation | Description |
|---|---|
| `POST` | Create a user |
| `GET` | Get one user |
| `GET` | Get a list with optional pagination |
| `PATCH` | Update full name / phone number |
| `DELETE` | Delete a user |

#### REST API Schema

| Functionality | API |
| :--- | :--- |
| 1. Create a new user | `POST /users` |
| 2. Get a list of users | `GET /users?limit={limit}&offset={offset}` |
| 3. Get a specific user | `GET /users/{id}` |
| 4. Update existing user information | `PATCH /users/{id}` |
| 5. Delete an existing user | `DELETE /users/{id}` |


#### Field Validation

**Full Name**
- ✅ Required field
- 📏 Minimum: **3 characters**
- 📏 Maximum: **100 characters**

**Phone Number**
- ⬜ Optional field
- 📏 Minimum: **10 characters** (if provided)
- 📏 Maximum: **15 characters** (if provided)
- 🔢 Must start with **`+`** and contain only digits

---

### 2. ✅ Task Management

> CRUD REST API for working with tasks. Each task is linked to an existing user as its author.

#### Available Operations

| Operation | Description |
|---|---|
| `POST` | Create a task |
| `GET` | Get one task |
| `GET` | Get a list with optional pagination |
| `GET` | Get tasks for a specific user |
| `PATCH` | Update title / description / `completed` field |
| `DELETE` | Delete a task |


#### REST API Schema

| Functionality | API |
| :--- | :--- |
| 1. Create a new task | `POST /tasks` |
| 2. Get a list of tasks | `GET /tasks?user_id={user_id}&limit={limit}&offset={offset}` |
| 3. Get a specific task | `GET /tasks/{id}` |
| 4. Update existing task information | `PATCH /tasks/{id}` |
| 5. Delete an existing task | `DELETE /tasks/{id}` |

#### Field Validation

**Title**
- ✅ Required field
- 📏 Minimum: **1 character**
- 📏 Maximum: **100 characters**

**Description**
- ⬜ Optional field
- 📏 Minimum: **1 character** (if provided)
- 📏 Maximum: **1000 characters** (if provided)

**`completed` Field**
- ✅ Required field (boolean value)

**`created_at` Field**
- ✅ Required field
- 🔒 Read-only — set **automatically** when the record is created in the database

**`completed_at` Field**
- ⬜ Optional field
- 🔒 Managed automatically by the application

#### Business Rules for `completed`

```text
completed == true   →   completed_at IS NOT NULL
                        completed_at >= created_at

completed == false  →   completed_at IS NULL
```

---

### 3. 📊 Task Statistics

> Analytical endpoint with flexible filtering.

#### REST API Schema

| Functionality | API |
| :--- | :--- |
| 1. Get task statistics | `GET /statistics?user_id={user_id}&from={from}&to={to}` |

#### Filters

- 🌐 **System-wide** — overall statistics
- 👤 **By specific user** — personal statistics
- 📅 **By time interval** — statistics for a period

#### Metrics

| Metric | Description |
|---|---|
| 📌 Total tasks created | Total number of tasks |
| ✅ Total tasks completed | Number of completed tasks |
| 📈 Completion rate | `completed / created × 100%` |
| ⏱ Average completion time | Average value of `completed_at - created_at` |

---
