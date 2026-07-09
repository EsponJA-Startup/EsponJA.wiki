# Data Modeling

← [Back to Home / Overview](00-Home-Overview)

All EsponJÁ entities are defined as **SQLModel** classes in `server/app/models.py`. SQLModel combines the responsibilities of database tables (SQLAlchemy) and validation schemas (Pydantic) into a single class. As a result, Python types (`str`, `bool`, `date`, `Decimal`, `uuid.UUID`) also define the API validation rules.

## 1. Entity-Relationship Diagram

```mermaid
erDiagram
    CLIENT ||--o{ SERVICE_REQUEST : "requests"
    PROFESSIONAL ||--o{ SERVICE_REQUEST : "fulfills (optional)"
    PROFESSIONAL ||--o{ SERVICE_REQUEST_REJECTION : "rejects"
    SERVICE_REQUEST ||--o{ SERVICE_REQUEST_REJECTION : "is rejected in"
    SERVICE_REQUEST ||--o{ SERVICE_RESCHEDULE_PROPOSAL : "receives proposals"

    CLIENT {
        uuid id PK
        string name
        string whatsapp_number
        string email
        string password
        bool email_verified
        string verification_token
        datetime created_at
    }

    PROFESSIONAL {
        uuid id PK
        string name
        string whatsapp_number
        string email
        string password
        string specialty
        string profile_picture_url
        float rating
        int review_count
        bool is_verified
        json badges
        decimal wallet_available
        decimal wallet_escrow
    }

    SERVICE_REQUEST {
        uuid id PK
        uuid client_id FK
        uuid professional_id FK "nullable"
        string status
        string service_type
        string home_type
        string bedrooms
        string bathrooms
        bool has_pets
        string zip_code
        string address
        date scheduled_date
        time scheduled_time
        decimal price
        string payment_status
    }

    SERVICE_REQUEST_REJECTION {
        uuid id PK
        uuid professional_id FK
        uuid service_request_id FK
        datetime created_at
    }

    SERVICE_RESCHEDULE_PROPOSAL {
        uuid id PK
        uuid service_request_id FK
        date proposed_date
        time proposed_time
        string requested_by_role
        string status
        datetime created_at
    }

    WAITLIST {
        uuid id PK
        string email
        string phone
        string intended_role
        string requested_service
        string first_access_password
        bool is_registered
        datetime created_at
    }
```

> **Note:** `WAITLIST` appears isolated in the diagram because, in the current schema, it **does not have a foreign key** to either `CLIENT` or `PROFESSIONAL`. The relationship between a waitlist invitation and the user account created later exists only at runtime (through the `waitlist_id` sent in the registration payload) and is tracked by the `is_registered` flag. While this is sufficient for the current single-use invitation workflow, it does not provide historical traceability through SQL joins. If auditability becomes a future requirement, adding an optional foreign key to `Client` or `Professional` should be considered.

## 2. Entities in Detail

### `Client`

Represents the end customer requesting household services.

- `id`: Automatically generated UUID serving as the primary key.
- `whatsapp_number`: Mandatory contact field since the original schema design.
- `email` / `password`: Used for authentication. Passwords are always stored as `bcrypt` hashes, never as plain text.
- `email_verified` / `verification_token`: Support an email verification workflow (`VerifyEmail.jsx` + `POST /api/auth/verify`).

  **Developer note:** In the current registration flow (`POST /api/auth/register`), `email_verified` is immediately set to `True` and `verification_token` to `None` when the account is created. This means that although email verification is fully implemented, it is not required by the current onboarding process, which instead relies on the waitlist-based **First Access** workflow explained in the next section.

- One-to-many relationship with `ServiceRequest`: a customer may create multiple service requests over time.

---

### `Professional`

Represents a service provider.

- `specialty`: Free-text field (e.g., *House Cleaning*, *Electrician*) selected from a predefined list in the registration form (`Register.jsx`).
- `rating` / `review_count`: Used by the customer matching algorithm. The frontend (`ClientHome.jsx`) applies a **Bayesian average** (`getWeightedRating`) to prevent professionals with very few high ratings from dominating the ranking.

```javascript
const getWeightedRating = (pro) => {
  const v = pro.review_count || 0;
  const R = pro.rating || 0;
  const C = 4.0; // Baseline rating
  const m = 10;  // Minimum review weight

  return (v * R + m * C) / (v + m);
};
```

- `badges`: List of strings stored as a JSON column, allowing new badges (e.g., *Verified*, *Top Rated*) to be added without database migrations.
- `wallet_available` / `wallet_escrow`: `Decimal` fields representing, respectively, the provider's available balance and escrow balance awaiting service confirmation.

  **Current status:** Both the schema and the UI (`ProviderHome.jsx`) already support these fields, but no backend endpoints currently automate balance transfers. Payment release remains part of the project's future roadmap.

---

### `ServiceRequest`

The core entity of the marketplace, representing a service request from booking through completion.

- `client_id`: Required.
- `professional_id`: **Intentionally nullable**. A request may be created without an assigned professional (`status = "Pending"`), or it may already target a specific professional selected by the customer.
- `status`: Free-text field with standardized values used throughout the application.

| Value | Meaning |
|---|---|
| `Pending` | Waiting for a professional to accept |
| `In Progress` | Accepted by a professional and scheduled |
| `Completed` | Service completed (currently marked manually by an administrator) |
| `Cancelled` | Cancelled by either the customer or the professional |

- `price` / `payment_status`: Optional fields currently populated manually. The original product design envisioned administrator-managed pricing (see `prompts.md`); automatic pricing has not yet been implemented.
- Relationships: belongs to one `Client` and optionally one `Professional`.

---

### `ServiceRequestRejection`

Join table recording when a professional explicitly rejects a pending service request (`POST /api/service-requests/{id}/reject`).

Its purpose is to ensure that rejected requests disappear **only from the rejecting professional's queue**, while remaining available to all other professionals. Without this table, one rejection would incorrectly remove the opportunity from the entire marketplace.

---

### `ServiceRescheduleProposal`

Represents an asynchronous negotiation of a new date and time for an existing `ServiceRequest`.

- `requested_by_role`: Stores who initiated the proposal (`"customer"` or `"provider"`), preventing the same party from accepting its own proposal (validated in `accept_reschedule_proposal`).
- `status`: Transitions from `Pending` to either `Accepted` or `Rejected`.

Only **one pending proposal** may exist at a time for a given `ServiceRequest`, a rule enforced by `create_reschedule_proposal`.

---

### `Waitlist`

Stores users interested in the platform before they create an account, collected through the landing page waitlist form (`CTA.jsx`).

- `intended_role`: Either `"customer"` or `"provider"`, capturing the user's intended role before registration.
- `requested_service`: Implementation of a **Painted Door Test**, consisting of a free-text field where users can describe services they would like to hire beyond cleaning (e.g., *Electrician*). This allows the team to validate demand for future service categories before investing in their implementation.
- `first_access_password`: Six-character hexadecimal code (`secrets.token_hex(3)`) generated during waitlist registration and used as the key for the **First Access** onboarding workflow (described in the Security section).
- `is_registered`: Boolean flag preventing the same invitation from being used more than once.

Continue to **[Authentication and Security →](02-Authentication-and-Security)**