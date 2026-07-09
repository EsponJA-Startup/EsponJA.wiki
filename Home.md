# EsponJÁ — Official Project Wiki

Welcome to the **EsponJÁ** technical wiki! This documentation covers the platform's architecture, data model, security, and business workflows. Its goal is to help new contributors understand the system end-to-end without having to read the entire codebase first.

**Wiki Pages:**

1. Home / Overview — you are here
2. [Data Modeling](01-Data-Modeling)
3. [Authentication and Security](02-Authentication-and-Security)
4. [Business Workflows](03-Business-Workflows)

---

## 1. The Problem and Value Proposition

The household services market in Brazil (house cleaning, deep cleaning, post-construction cleaning, etc.) is still largely informal. Most services are hired through WhatsApp groups or word-of-mouth referrals, with no identity verification, no attendance guarantee, and no formal recourse if the service is poorly executed.

This creates two symmetrical problems:

- **For customers:** uncertainty about inviting a stranger into their home, concerns regarding punctuality and service quality, and no formal guarantee if problems arise.
- **For professionals:** difficulty building a verifiable reputation and generating recurring demand beyond personal referrals.

**EsponJÁ** is a *trust-first* marketplace MVP that addresses these challenges by connecting urban customers with pre-verified cleaning professionals, replacing informal referrals with a curated and secure hiring experience. Its core value pillars (see `Features.jsx`) are:

| Pillar | Practical Meaning |
|---|---|
| **Identity Verification** | Every professional undergoes identity and background verification before joining the active marketplace (`Professional.is_verified`). |
| **Active Confirmation** | The platform formalizes and tracks bookings through `ServiceRequest`, reducing no-shows and enabling accountability. |
| **Verified Reviews** | A professional's `rating` and `review_count` are only generated from services actually completed through the platform. |
| **Service Guarantee** | Active customer support in case of unsatisfactory service (currently managed operationally outside the system). |

## 2. Technology Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 18 + Vite, React Router DOM v7, Axios, Lucide Icons, React Markdown |
| **Backend** | Python 3.11+, FastAPI, SQLModel (SQLAlchemy + Pydantic), Uvicorn |
| **Database** | Managed PostgreSQL via **Neon** (production) / SQLite (local development) |
| **Authentication** | JWT (`PyJWT`) stored in an `HttpOnly` cookie, passwords hashed with `bcrypt` |
| **Email Automation** | Self-hosted **n8n** (Docker) + SMTP credentials |
| **AI / Chatbot** | Google Gemini API (`gemini-2.5-flash`) via the `google-genai` SDK with **Function Calling** |
| **Rate Limiting** | `slowapi` |
| **Frontend Hosting** | Vercel |
| **Backend Hosting** | Render |
| **Local Containers** | Docker / `docker-compose` (n8n + PostgreSQL for n8n) |
| **License** | AGPL-3.0 |

## 3. High-Level Architecture

The diagram below illustrates how the main components interact. The frontend never communicates directly with either n8n or Gemini—all requests pass through the backend, which acts as the application's central orchestrator.

```mermaid
flowchart LR
    subgraph ClientSide["Client / Browser"]
        FE["React + Vite<br/>(hosted on Vercel)"]
    end

    subgraph ServerSide["Backend"]
        API["FastAPI + SQLModel<br/>(hosted on Render)"]
    end

    subgraph DataLayer["Persistence"]
        DB[("PostgreSQL<br/>via Neon")]
    end

    subgraph Automation["Email Automation"]
        N8N["n8n<br/>(Docker container)"]
        SMTP["SMTP Server"]
    end

    subgraph AI["Artificial Intelligence"]
        GEMINI["Google Gemini API<br/>(gemini-2.5-flash)"]
    end

    FE -- "HTTPS + HttpOnly Cookie<br/>/api/*" --> API
    API -- "SQL via SQLModel/SQLAlchemy" --> DB
    API -- "POST /webhook/waitlist-esponja" --> N8N
    N8N -- "Sends email (access code)" --> SMTP
    API -- "Function Calling<br/>tools=[create_booking]" --> GEMINI
    GEMINI -- "Response text + function call" --> API
```

**Architecture highlights:**

- The frontend never stores authentication tokens in `localStorage`. User sessions are maintained through `HttpOnly` cookies, significantly reducing exposure to XSS attacks (see the [Authentication and Security](./02-Authentication-and-Security.md) page for details).
- **n8n** is currently the project's only automation service and is responsible for sending transactional emails, such as the waitlist "First Access" code.
- Gemini never interacts directly with the database. It can only create service bookings through an explicitly defined and controlled Python function (`create_booking`) exposed as a **tool**. The language model never executes SQL directly.
- An alternative deployment path also exists through `api/index.py` and `vercel.json`, allowing FastAPI to run as a serverless function on Vercel so that both the frontend and API share the same domain. However, the officially documented deployment uses **Render** for the backend and **Neon** for the database, with the frontend hosted on Vercel consuming the API via `VITE_API_URL`.

## 4. Project Structure (Overview)

```text
esponja/
├── client/                # React + Vite frontend
│   └── src/
│       ├── components/    # Reusable UI components (Navbar, Hero, CTA, Chatbot...)
│       ├── pages/         # Route-based pages (Login, ClientHome, ProviderHome...)
│       └── services/      # api.js — centralized Axios instance
├── server/                # FastAPI backend
│   ├── main.py            # API entry point
│   └── app/
│       ├── auth.py        # JWT creation and validation
│       ├── database.py    # SQLModel engine and database initialization
│       ├── models.py      # Database entities
│       ├── schemas.py     # Pydantic request/response models
│       └── utils/chatbot.py # Gemini integration
├── n8n_workflows/         # Exported email automation workflow
└── docker-compose.yml     # Starts n8n + PostgreSQL for local development
```

Continue to **[Data Modeling →](01-Data-Modeling)**