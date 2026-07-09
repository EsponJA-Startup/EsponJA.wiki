# Backend and Architecture (FastAPI + SOLID)

## Modular Refactoring and SOLID Principles

In the early stages of development, EsponJÁ's backend operated on a monolithic model, where the `main.py` file concentrated application initialization, rate limiting rules, validation schemas (Pydantic), and all business endpoints.

To increase maintainability and apply the **Single Responsibility Principle (SRP)** and the **Open/Closed Principle (OCP)** from SOLID, the architecture was refactored. Now, `main.py` acts exclusively as the application's orchestrator (entry point), delegating business responsibilities to specific modules using FastAPI's `APIRouter`.

### New Backend Directory Structure

Below is the updated diagram of our modular folder structure:

```mermaid
graph TD
    server["server/"]
    main["main.py (Orchestrator)"]
    app["app/"]
    routers["routers/ (Segregated Endpoints)"]
    schemas["schemas.py (Pydantic Models)"]
    limiter["limiter.py (Rate Limiting)"]
    auth["auth.py (JWT/Password Logic)"]
    database["database.py (Connection and Session)"]
    models["models.py (SQLModel Tables)"]

    server --> main
    server --> app
    app --> routers
    app --> schemas
    app --> limiter
    app --> auth
    app --> database
    app --> models

    routers --> r1["auth.py"]
    routers --> r2["waitlist.py"]
    routers --> r3["services.py"]
    routers --> r4["users.py"]
    routers --> r5["chat.py"]


```
Continue to **[Testing CICD →](05-Testing-CICD)**