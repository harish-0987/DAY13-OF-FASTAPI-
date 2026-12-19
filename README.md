# FastAPI Learning Topics

A practical roadmap for learning FastAPI, from the first endpoint to a production-ready API.

## 1. FastAPI Fundamentals
- What FastAPI is and when to use it
- ASGI, Starlette, and Pydantic at a high level
- Installing FastAPI and running the development server
- Automatic interactive API docs: Swagger UI and ReDoc

## 2. Routes and HTTP Basics
- Path operations and HTTP methods
- Path parameters and query parameters
- Status codes and response headers
- Route organization with `APIRouter`

## 3. Request and Response Data
- Request bodies and Pydantic models
- Field types, constraints, and validation
- Optional fields and nested models
- Response models and filtering returned data
- Returning lists, status codes, and custom headers

## 4. Dependencies
- Declaring dependencies with `Depends`
- Sharing common validation and database logic
- Dependency scopes and cleanup with `yield`
- Dependency overrides in tests

## 5. Errors and Configuration
- Raising `HTTPException`
- Custom exception handlers
- Environment-based settings and secrets
- CORS configuration

## 6. Database and CRUD APIs
- Connecting an ORM or database client
- Creating, reading, updating, and deleting records
- Database sessions and lifecycle management
- Transactions, pagination, and filtering
- Database migrations

## 7. Authentication and Authorization
- Password hashing and safe credential handling
- OAuth2 password flow and bearer tokens
- JWT access tokens and expiration
- Protecting routes with role- or permission-based checks

## 8. Async and Background Work
- `async def` versus `def` path operations
- Awaiting asynchronous I/O
- Background tasks for lightweight follow-up work
- When to use a task queue for longer jobs

## 9. Middleware and Application Lifecycle
- Middleware for request/response processing
- Startup and shutdown using lifespan handlers
- Logging, request IDs, and health-check endpoints

## 10. Testing
- Testing endpoints with `TestClient` or HTTPX
- Testing validation and error responses
- Overriding dependencies in tests
- Isolating tests from production data

## 11. Deployment and Operations
- Production ASGI servers and worker processes
- Containerizing an API
- Configuration and secret management
- HTTPS, reverse proxies, and trusted hosts
- Logging, monitoring, and readiness checks

## Suggested Practice Project
Build a small task-management API with user registration and login, CRUD endpoints, database persistence, pagination, tests, and a health check. Add each feature as a separate exercise while following the topics above.

## Further Reading
- [FastAPI documentation](https://fastapi.tiangolo.com/)
- [Pydantic documentation](https://docs.pydantic.dev/)
- [Starlette documentation](https://www.starlette.io/)
