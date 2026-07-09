# Authentication and Security

← [Back to Data Modeling](01-Data-Modeling)

EsponJÁ does not rely on a third-party authentication provider. Instead, user sessions are implemented using **JWT stored in an `HttpOnly` cookie**, and account creation is only possible through a validated invitation from the Waitlist via the **First Access** (*Two-Phase Registration*) workflow. This page explains both authentication mechanisms and how the frontend and backend enforce role-based access control (RBAC).

## 1. JWT Sessions with `HttpOnly` Cookies

### Why cookies instead of `localStorage`?

Storing authentication tokens in `localStorage` exposes user sessions to any JavaScript injected through an XSS attack. An `HttpOnly` cookie **cannot be accessed by JavaScript**—the browser automatically attaches it to requests, and the frontend never needs (or is able) to access the token directly.

For this reason, `client/src/services/api.js` does not inject an `Authorization` header: authentication is handled entirely through the cookie.

### Token Lifecycle

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Frontend (Axios)
    participant BE as Backend (FastAPI)

    Note over U,BE: Login
    U->>FE: Email + password
    FE->>BE: POST /api/auth/login
    BE->>BE: bcrypt.checkpw() validates password
    BE->>BE: create_access_token() generates JWT (expires in 24h)
    BE-->>FE: Set-Cookie - access_token (HttpOnly, Secure, SameSite=Lax)

    Note over FE,BE: Subsequent Requests
    FE->>BE: Any request to /api/* (cookie automatically attached by browser)
    BE->>BE: get_current_user reads access_token cookie and decodes it using PyJWT
    BE-->>FE: 200 OK (valid) or 401 (missing/expired)

    Note over FE: Global Axios Interceptor
    FE->>FE: If response is 401 or 403, clear local state and redirect to login
```

Relevant excerpts from `server/app/auth.py`:

```python
def create_access_token(data: dict):
    to_encode = data.copy()
    expire = datetime.utcnow() + timedelta(hours=ACCESS_TOKEN_EXPIRE_HOURS)  # 24h
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, SECRET_KEY, algorithm="HS256")

def get_current_user(request: Request):
    token = request.cookies.get("access_token")
    if not token:
        raise HTTPException(status_code=401, detail="Not authenticated")
    payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
    return {"user_id": payload.get("sub"), "role": payload.get("role")}
```

The JWT payload contains only `sub` (the user ID or `"admin"`) and `role` (`customer`, `provider`, or `admin`)—the minimum amount of information required for authorization, without embedding sensitive user data.

**Logout** (`POST /api/auth/logout`) simply calls `response.delete_cookie(...)` using the same cookie attributes, ensuring the browser removes the session cookie.

### Security Best Practices Already Implemented

- **Passwords are hashed using `bcrypt`**, never stored in plain text.
- **User enumeration / timing attack mitigation:** when a login attempt uses an email that does not exist, the backend still executes `verify_password()` against a fixed `DUMMY_PASSWORD_HASH`. This keeps response times similar between "email not found" and "incorrect password", preventing attackers from identifying registered email addresses through timing analysis.
- **Administrator authentication** uses environment variables (`ADMIN_EMAIL` / `ADMIN_PASSWORD`) and compares credentials using `hmac.compare_digest()` instead of `==`, reducing susceptibility to timing attacks.
- **Rate limiting** is implemented through `slowapi`:
  - `login` and `register`: **5 requests/minute** per IP
  - `first-access` and `waitlist`: **10 requests/minute**
  - `chat`: **20 requests/minute**

These limits provide an initial layer of protection against brute-force attacks and API abuse.

### Technical Note: CORS and `allow_credentials`

A deployment detail documented in `client/README.md` is worth noting for anyone modifying CORS settings.

In production, combining `allow_credentials=True` with `allow_origins=["*"]` caused Uvicorn to fail silently during startup, since this configuration is forbidden by the CORS specification.

The current solution is:

- `allow_origins=["*"]`
- `allow_credentials=False`

This configuration works for the current deployment, but developers should keep in mind that cross-domain cookies (Vercel ↔ Render) typically require `allow_credentials=True` together with an explicit list of trusted origins. This is something to revisit if the application expands to multiple frontend domains.

---

## 2. First Access (Two-Phase Registration)

EsponJÁ **does not allow open registration**. Every account is created from a validated invitation originating from the Waitlist through a two-step onboarding process.

This provides full control over who joins the platform during the MVP phase while also ensuring that the supplied email address is reachable, since the access code is delivered by email.

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Frontend (React)
    participant BE as Backend (FastAPI)
    participant N8N as n8n
    participant DB as PostgreSQL

    Note over U,DB: Phase 0 — Join the Waitlist
    U->>FE: Submit email and phone (Landing Page CTA)
    FE->>BE: POST /api/waitlist
    BE->>DB: INSERT Waitlist (first_access_password generated using secrets.token_hex)
    BE->>N8N: POST /webhook/waitlist-esponja
    N8N-->>U: Email containing confirmation code

    Note over U,DB: Phase 1 — First Access
    U->>FE: Open /first-access and enter email + code
    FE->>BE: POST /api/auth/first-access
    BE->>DB: Find Waitlist entry by email
    BE->>BE: Validate confirmation code and is_registered == false
    BE-->>FE: waitlist_id, email, phone, intended_role

    Note over U,DB: Phase 2 — Restricted Registration
    FE->>U: Redirect to /register (pre-filled information)
    U->>FE: Complete name, password, specialty (if provider)
    FE->>BE: POST /api/auth/register (including waitlist_id and first_access_password)
    BE->>DB: Revalidate Waitlist (ID + code + email + is_registered)
    BE->>DB: Create Client or Professional (password hashed with bcrypt)
    BE->>DB: UPDATE Waitlist SET is_registered = true
    BE-->>FE: 200 OK { role, user_id }
    FE-->>U: Success page → redirect to /login
```

### Why validate the invitation twice?

The first validation (`/api/auth/first-access`) exists solely to provide immediate user feedback and allow navigation to the registration page.

The second validation, performed inside `/api/auth/register`, is the one that actually matters. It prevents users from bypassing Phase 1 by calling the registration endpoint directly, and it atomically sets `is_registered = True` within the same transaction that creates the user account, ensuring the invitation code cannot be reused.

On the frontend, `Register.jsx` reinforces this rule. If someone attempts to access `/register` without coming from the First Access flow (i.e., without `location.state.waitlist_id`), a `useEffect` automatically redirects them back to `/first-access`.

---

## 3. Frontend Route Protection

`ProtectedRoute.jsx` is a lightweight client-side route guard used by `App.jsx` to wrap protected pages:

```jsx
export default function ProtectedRoute({ children, allowedRoles }) {
  const userRole = localStorage.getItem('user_role');

  if (!userRole) {
    return <Navigate to="/login" replace />;
  }

  if (allowedRoles && !allowedRoles.includes(userRole)) {
    if (userRole === 'customer') return <Navigate to="/client/home" replace />;
    if (userRole === 'provider') return <Navigate to="/provider/home" replace />;
    if (userRole === 'admin') return <Navigate to="/admin" replace />;
    return <Navigate to="/" replace />;
  }

  return children;
}
```

**Important:** this is purely a UX optimization—it is **not** the application's security boundary.

The `user_role` stored in `localStorage` is only used by React to determine what should be rendered. Any user could manually modify this value in their browser.

Actual security is enforced by the backend. Every protected endpoint receives:

```python
current_user: dict = Depends(get_current_user)
```

which decodes the JWT stored in the `HttpOnly` cookie (impossible to forge without the `SECRET_KEY`) and retrieves the user's real role before authorizing the request.

---

## 4. Backend RBAC (Role-Based Access Control)

The system defines three roles:

- `customer`
- `provider`
- `admin`

The administrator is not represented by a database record. Instead, administrator authentication is determined exclusively through the `ADMIN_EMAIL` and `ADMIN_PASSWORD` environment variables during login.

Each endpoint determines what each role is allowed to do while also enforcing **IDOR (Insecure Direct Object Reference)** protections to prevent users from manipulating resources that belong to others simply by changing an ID in the URL.

Example from `update_service_request`:

```python
if role == "customer" and str(db_request.client_id) != user_id:
    raise HTTPException(status_code=403, detail="Not authorized")
elif role == "provider":
    if db_request.professional_id and str(db_request.professional_id) != user_id:
        raise HTTPException(status_code=403, detail="Not authorized to modify another professional's request")
    elif not db_request.professional_id:
        if db_request.status != "Pending":
            raise HTTPException(status_code=400, detail="This request has already been accepted by another professional.")
        if update_data.professional_id != uuid.UUID(user_id) or update_data.status != "In Progress":
            raise HTTPException(status_code=403, detail="Providers can only accept pending requests")
```

Permission summary:

| Resource | Customer | Provider | Admin |
|---|---|---|---|
| Create `ServiceRequest` | ✅ (for themselves) | ❌ | ✅ (for any customer) |
| View `ServiceRequest` | Own requests only | Own requests + unassigned pending requests | All |
| Accept / Reject `ServiceRequest` | ❌ | ✅ (pending requests only) | — |
| Edit an assigned request | Own requests only | Own assigned requests only | ✅ |
| View `Professional` list | ✅ | — | ✅ |
| View `Client` list | ❌ | ❌ | ✅ |
| Use the Chatbot (`/api/chat`) | ✅ | ❌ | ❌ |

Continue to **[Business Workflows →](03-Business-Workflows)**