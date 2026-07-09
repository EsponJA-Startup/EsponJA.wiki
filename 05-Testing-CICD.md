# Automated Testing and CI/CD

To ensure our marketplace continues to work securely as new features are added, we implemented a culture of automated testing and Continuous Integration (CI).

## Frontend Testing (Vitest + React Testing Library)

Our frontend tests are located in the `client/src/tests/` directory and use **Vitest** (Vite's integrated test runner) alongside the **React Testing Library** (RTL) to simulate real user behavior.

*   **Protected Routes (`ProtectedRoute.test.jsx`):** Ensures unauthenticated users are redirected to `/login` and that role restrictions (e.g., a customer trying to access the provider page) work flawlessly.
*   **Registration Flow (`Register.test.jsx`):** Simulates the complete "First Access" journey, validating data pre-filling, dynamic field display by role (e.g., specialty only for providers), strict password matching validation, and successful registration.
*   **Chatbot Behavior (`Chatbot.test.jsx`):** Tests the virtual assistant's conditional rendering, ensuring unauthenticated visitors see the block message while clients can access the scheduling flow.

## Backend Testing (Pytest + HTTPX)

On the backend, tests reside in `server/tests/`. We use **Pytest** as our testing framework and **HTTPX** to make asynchronous calls to our endpoints (integration tests).

*   **What we test:** We validate authentication flows, JWT token generation and revocation, as well as CRUD logic for services (requests, acceptances, and cancellations).
*   **Setup (`conftest.py`):** Uses Pytest fixtures to create test databases (in-memory SQLite), ensuring each test case runs in a clean environment without affecting the development database.

## Continuous Integration (CI/CD with GitHub Actions)

We have an automated pipeline configured in `.github/workflows/test.yml`. Whenever a Pull Request is opened or updated on the `main` branch, GitHub Actions spins up a clean environment (Node.js and Python) and runs all frontend and backend tests.

Continue to **[Metrics Code Quality→](06-Metrics-Code-Quality)**