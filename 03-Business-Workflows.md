# Business Workflows

← [Back to Authentication and Security](02-Authentication-and-Security)

This page describes the three most important operational workflows in EsponJÁ: the **service request lifecycle**, **email automation through n8n**, and the **generative AI chatbot** that creates bookings through conversation.

## 1. Service Request Workflow (`ServiceRequest`)

A service request can be created in two ways: through the structured form (`ServiceRequest.jsx`, accessed from the customer dashboard) or through the Chatbot (Section 3 of this page). In both cases, the request enters the system with `status = "Pending"`.

```mermaid
flowchart TD
    A["Customer creates ServiceRequest<br/>(form or chatbot)"] -->|"status: Pending"| B{"Was a specific<br/>professional pre-selected?"}
    B -- No --> C["Visible to all providers<br/>as 'Pending'"]
    B -- "Yes (direct booking)" --> C

    C --> D{"Provider decides"}
    D -- Accept --> E["status: In Progress<br/>professional_id assigned"]
    D -- Reject --> F["Creates ServiceRequestRejection<br/>(removed from this provider's queue)"]
    F --> C

    E --> G{"Does either party want<br/>to change the date/time?"}
    G -- "Yes (at least 24 hours in advance)" --> H["Creates ServiceRescheduleProposal<br/>status: Pending"]
    H --> I{"Other party responds"}
    I -- Accept --> J["Updates scheduled_date/time<br/>Proposal → Accepted"]
    I -- Reject --> K["Proposal → Rejected"]
    J --> E
    K --> E

    E --> M{"Customer or provider cancels<br/>(at least 24 hours in advance)?"}
    M -- Yes --> N["status: Cancelled"]

    E --> O["Service is completed"]
    O --> P["Admin marks status as Completed<br/>(via AdminDashboard)"]
```

### Important Business Rules

- **Accepting** (`PATCH /api/service-requests/{id}` with `status="In Progress"` and `professional_id=self`) is only allowed if the request is still `Pending` and has no assigned professional (or is already assigned to the professional attempting to accept it).
- **Rejecting** (`POST /api/service-requests/{id}/reject`) does not delete or cancel the request. Instead, it creates a `ServiceRequestRejection`, removing the request only from the rejecting provider's queue while keeping it available to all other providers.
- **Rescheduling** (`POST /api/service-requests/{id}/reschedule-proposals`) and **Cancelling** (`POST /api/service-requests/{id}/cancel`) are only allowed if there are **at least 24 hours** before the scheduled service. This rule is enforced both when creating proposals and when accepting or cancelling them, protecting both parties from last-minute changes.
- Only **one pending rescheduling proposal** may exist at a time for a given `ServiceRequest`, and the party that created the proposal cannot accept it themselves. These rules are enforced in the backend, not merely hidden in the UI.
- Transitioning a request to `Completed` is currently **a manual process**, performed by an administrator through `AdminDashboard.jsx`. There is not yet an automatic trigger based on the scheduled service date and time.

---

## 2. n8n Integration

n8n runs locally through `docker-compose.yml`, using one container for the automation engine and a separate PostgreSQL instance dedicated exclusively to n8n's internal state—it is **not the same database used by the application**.

The workflow exported in `n8n_workflows/automation_esponja.json` currently contains two nodes:

1. **Webhook Waitlist** — listens for `POST /webhook/waitlist-esponja`.
2. **Send Waitlist Email** — builds and sends, via SMTP, an email containing the `first_access_password` received in the request payload.

```mermaid
sequenceDiagram
    participant BE as Backend (FastAPI)
    participant N8N as n8n (Docker Container)
    participant SMTP as SMTP Server
    participant U as User

    BE->>N8N: POST /webhook/waitlist-esponja - email, phone, first_access_password
    activate N8N
    N8N->>N8N: "Webhook Waitlist" node receives the payload
    N8N->>SMTP: "Send Waitlist Email" node builds and sends the email
    SMTP-->>U: Email containing the confirmation code
    deactivate N8N
```

On the backend, this request is executed inside `join_waitlist` (`server/main.py`) using `httpx.AsyncClient`.

The implementation is intentionally resilient: if n8n is unavailable, the waitlist registration **is not rolled back**. Instead, the error is simply logged (`logging.error`), ensuring that an unavailable email automation service does not interrupt the primary user experience.

> **Developer note:** the `register()` endpoint also attempts to trigger a second webhook (`/webhook/registro-esponja`) intended to notify users when their account is successfully created. This endpoint **does not yet exist** in the exported workflow (`n8n_workflows/automation_esponja.json`), so it currently results in a silent failure (caught by a generic `try/except` block and printed to the console). If your team depends on a welcome email, consider adding this second Webhook node to the n8n workflow.

To run n8n locally:

1. Start the containers with `docker-compose up -d`.
2. Open `http://localhost:5678` (credentials are defined in `docker-compose.yml`).
3. Import the exported workflow JSON.
4. Configure the SMTP credentials in the email node.
5. Activate the workflow.

---

## 3. AI Booking Chatbot (Gemini Function Calling)

The chatbot (`Chatbot.jsx`) is a **button-driven wizard**, not a free-form text chat.

Its purpose is to collect the nine pieces of information required to create a booking in a structured way:

- Service type
- Property type
- Number of bedrooms
- Number of bathrooms
- Pets
- ZIP code
- Address
- Date
- Time

Input validation is performed throughout the process (for example, ZIP code validation using regular expressions).

What makes this workflow "intelligent" happens **after** the wizard finishes.

Instead of calling `POST /api/service-requests` directly, the frontend builds a **simulated conversation history** by rewriting the wizard questions and user responses as dialogue turns. This conversation is then sent to `POST /api/chat`.

From that conversation history, **Gemini** decides whether to invoke the `create_booking` function. It is this function call—not the frontend—that actually creates the booking in the database.

```mermaid
sequenceDiagram
    participant U as Customer
    participant FE as Chatbot.jsx
    participant BE as POST /api/chat
    participant GM as Gemini (gemini-2.5-flash)
    participant DB as PostgreSQL

    U->>FE: Completes the wizard (service, property, pets, ZIP code, address, date, time)
    FE->>FE: Builds simulated conversation history
    FE->>BE: POST /api/chat { history }
    BE->>GM: chat.send_message with tools=[create_booking]
    GM->>GM: Determines whether all required information has been collected
    GM->>BE: Function call create_booking(args)
    BE->>DB: INSERT ServiceRequest (status: Pending)
    DB-->>BE: OK
    BE-->>GM: Function result (success message)
    GM-->>BE: Final natural-language response
    BE-->>FE: { reply, booked: true }
    FE-->>U: Displays confirmation and a "New Booking" button
```

### How Function Calling Is Implemented (`server/app/utils/chatbot.py`)

The backend defines a regular Python function with type hints and a docstring. The `google-genai` SDK automatically converts it into a callable *tool* for the language model.

```python
def create_booking(service_type: str, home_type: str, bedrooms: str, bathrooms: str,
                    has_pets: bool, cep: str, address: str,
                    scheduled_date: str, scheduled_time: str) -> str:
    """Creates a service booking on the EsponJÁ platform and returns success or failure."""
    request = ServiceRequest(
        client_id=uuid.UUID(client_id),
        service_type=service_type,
        home_type=home_type,
        bedrooms=bedrooms,
        bathrooms=bathrooms,
        has_pets=has_pets,
        cep=cep,
        address=address,
        scheduled_date=datetime.strptime(scheduled_date, "%Y-%m-%d").date(),
        scheduled_time=datetime.strptime(scheduled_time, "%H:%M").time()
    )
    db_session.add(request)
    db_session.commit()
    booking_created["status"] = True
    return "Booking created successfully!"
```

The function is supplied to Gemini through:

```python
config=types.GenerateContentConfig(
    tools=[create_booking],
    ...
)
```

A `SYSTEM_INSTRUCTION` guides Gemini's behavior: it must collect the required nine pieces of information by asking at most two questions at a time, and **only then** invoke `create_booking`.

When the model decides to call the function, the Gemini SDK automatically executes it, injects its result back into the conversation, and only then generates the final natural-language response.

### Important Design Considerations

- **The language model never interacts directly with the database.** The only action Gemini can perform is calling this specific typed function. It does not generate SQL nor does it have unrestricted access to the database session.
- **`booking_created["status"]`** is a mutable dictionary used as a closure flag, allowing the backend to determine whether the function executed successfully. This enables the API to return `"booked": true`, allowing the frontend to lock the wizard and present the **New Booking** option.
- Bookings created through the chatbot enter the system exactly like manually created bookings: they start with `status = "Pending"`, have no assigned `professional_id`, and follow the same acceptance and rejection workflow described in Section 1.
- The `/api/chat` endpoint is restricted to users whose role is `customer`. If a provider or an unauthenticated visitor attempts to use it, the application returns an informative message instead of a technical error. On the frontend, unauthenticated visitors already see the chatbot input disabled through the `isCustomer` check in `Chatbot.jsx`.

Continue to **[Backend Architecture →](04-Backend-Architecture)**