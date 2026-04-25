# Architecture

## Architectural Overview
The system is designed using a layered, modular architecture built with NestJS and Prisma ORM. It follows RESTful API principles and is organized into feature-based modules such as Authentication, Reports, Incidents, Routes, Alerts, and Checkpoints.

This architecture enables scalability, maintainability, and clear separation of concerns, while supporting complex workflows such as report moderation, incident verification, alert generation, and route estimation.

In addition to REST APIs, the system includes a GraphQL layer (Bonus requirement) for flexible read-only queries.

---

## System Modules (Feature-Based Design)

The application is divided into independent modules, each responsible for a specific domain:

- AuthModule → authentication and token management
- CitizenReportsModule → report creation, moderation, and voting
- IncidentsModule → incident lifecycle management
- CheckpointsModule → checkpoint tracking and status history
- RoutesModule → route estimation and optimization
- AlertsModule → alert generation and delivery tracking
- AlertSubscriptionsModule → user subscriptions for alerts

Each module contains:
- Controller (API endpoints)
- Service (business logic)
- DTOs (validation)
- Guards and decorators (security)

---

## Controller Layer (API Layer)

The controller layer handles all incoming HTTP requests.

Responsibilities include:
- Mapping endpoints (e.g., `/api/v1/reports`)
- Validating input using DTOs
- Applying guards (authentication & authorization)
- Returning structured responses

Example:
- `POST /api/v1/reports` → Create report (protected + throttled)
- `GET /api/v1/reports` → Retrieve reports (moderator/admin only)

Security is enforced using:
- JwtAuthGuard
- RolesGuard
- Custom decorators such as `@CurrentUser`

---

## Service Layer (Business Logic Layer)

The service layer contains all core system logic.

Responsibilities include:
- Implementing workflows and rules
- Handling moderation and approval processes
- Managing report lifecycle and voting
- Linking reports to incidents
- Generating alerts
- Handling route estimation logic

Examples from your system:
- Approving/rejecting reports
- Merging duplicate reports
- Voting on reports
- Incident verification
- Alert triggering after important events

---

## Data Access Layer (Prisma ORM)

The system uses Prisma ORM for database access.

Responsibilities include:
- Querying and mutating data
- Managing relations between entities
- Supporting clean and type-safe database operations

Example:
- `prisma.report.create()`
- `prisma.refreshToken.create()`

---

## Database Layer (PostgreSQL)

A relational PostgreSQL database is used to ensure consistency and integrity.

Core entities include:
- Users
- RefreshTokens (for secure authentication)
- Reports and ReportVotes
- Incidents and IncidentStatusHistory
- Checkpoints and CheckpointStatusHistory
- Alerts and AlertSubscriptions
- Routes
- ExternalApiLogs

The schema supports:
- Auditability (history tables)
- Moderation tracking
- Token revocation and security

---

## Authentication and Authorization Layer

Authentication is implemented using JWT.

### Tokens:
- Access Token (short-lived)
- Refresh Token (stored hashed in DB)

### Features:
- Secure login & registration
- Token rotation (refresh flow)
- Logout by revoking refresh tokens

### Authorization:
- Role-based (citizen, moderator, admin)
- Guards:
  - JwtAuthGuard
  - RolesGuard

---

## Security Enhancements

The system includes multiple security mechanisms:

- Password hashing using bcrypt
- Refresh token hashing (SHA-256)
- Token expiration handling
- Rate limiting using ThrottlerModule
- Protected endpoints using guards

Example:
- Report creation is throttled (limit requests per minute)

---

## External Integration Layer

The system integrates with external APIs such as:

- Routing APIs (for route estimation)
- Weather APIs (for environmental data)

Responsibilities:
- Handling API requests
- Managing failures and retries
- Logging API interactions
- Supporting caching (optional)

All external interactions are tracked in:
- `ExternalApiLog` table

---

## Event-Driven Behavior

Some workflows are event-driven:

Examples:
- Generating alerts when incidents are verified
- Creating incidents after report approval
- Triggering route calculations on demand

---

## GraphQL Layer (Bonus)

As part of the bonus requirement, GraphQL is implemented alongside REST APIs.

Purpose:
- Provide flexible and efficient data querying
- Reduce over-fetching

Use cases:
- Fetching reports with nested relations
- Querying incidents and alerts

GraphQL runs in parallel with REST APIs without replacing them.

---

## Request Lifecycle

A typical request flows as follows:

1. Client sends HTTP request
2. Controller validates request (DTOs)
3. Guards verify authentication/authorization
4. Request is forwarded to Service layer
5. Service executes business logic
6. Prisma interacts with the database
7. External APIs may be called if needed
8. Response is returned to the client

---

## Design Principles

### Separation of Concerns
Each layer handles a specific responsibility.

### Modularity
Each feature is isolated in its own module.

### Scalability
New modules and features can be added بسهولة.

### Maintainability
Clear structure makes debugging and extension easier.

### Testability
Business logic is isolated in services, enabling easier testing.

---

## Advantages

- Clean modular architecture
- Strong separation between layers
- Secure authentication system
- Supports complex real-world workflows
- Easy to extend and maintain

---

## Future Improvements

- Introduce Redis caching layer
- Add message queues (e.g., RabbitMQ)
- Implement real-time alerts (WebSockets)
- Improve GraphQL coverage
- Add advanced monitoring and logging