# Design Patterns

## Overview
The system applies several design patterns to improve maintainability, scalability, and code organization. These patterns are reflected in the structure of NestJS modules, services, and integrations with external systems.

The use of these patterns helps enforce clean architecture principles and reduces coupling between system components.

---

## Facade Pattern

### Description
The Facade Pattern is used to provide a simplified interface to complex subsystems.

### Implementation in the Project
In this system, the **service layer acts as a facade** between controllers and lower-level operations such as database access and external API calls.

### Examples
- `CitizenReportsService` encapsulates:
  - Report creation
  - Moderation (approve/reject)
  - Merging reports
  - Voting logic
- `AuthService` encapsulates:
  - Registration
  - Login
  - Token generation
  - Refresh token rotation
  - Logout

Controllers interact with a single service method instead of dealing with multiple components.

### Benefits
- Reduces complexity in controllers
- Centralizes business logic
- Improves readability and maintainability

---

## Adapter Pattern

### Description
The Adapter Pattern is used to convert external API responses into a format compatible with the system.

### Implementation in the Project
External services (such as routing or weather APIs) are wrapped inside dedicated service classes that transform external responses into internal models.

### Examples
- Route estimation service adapts:
  - External routing API response → internal route structure
- Weather integration adapts:
  - External weather data → system-specific format

### Benefits
- Isolates external dependencies
- Makes switching APIs easier
- Improves system flexibility

---

## Dependency Injection Pattern

### Description
Dependency Injection (DI) is used to manage dependencies between classes.

### Implementation in the Project
NestJS provides built-in DI, and it is used extensively across the system.

### Examples
- Controllers inject services:
  - `AuthController → AuthService`
  - `CitizenReportsController → CitizenReportsService`
- Services inject:
  - `PrismaService`
  - `JwtService`

### Benefits
- Loose coupling
- Easier testing (mocking dependencies)
- Better modularity

---

## Repository Pattern (via Prisma)

### Description
The Repository Pattern abstracts database access.

### Implementation in the Project
Although Prisma is used directly, it acts as a repository layer by abstracting raw SQL queries.

### Examples
- `prisma.user.findUnique()`
- `prisma.refreshToken.create()`
- `prisma.report.findMany()`

### Benefits
- Cleaner data access
- Type-safe queries
- Reduced boilerplate

---

## Guard Pattern (Authorization Layer)

### Description
Guards are used to control access to routes based on authentication and roles.

### Implementation in the Project
Custom and built-in guards are used to protect endpoints.

### Examples
- `JwtAuthGuard` → verifies JWT tokens
- `RolesGuard` → checks user roles (admin, moderator, citizen)

### Benefits
- Centralized security logic
- Reusable authorization rules
- Cleaner controllers

---

## Strategy Pattern (Authentication Strategies)

### Description
The Strategy Pattern allows selecting different authentication strategies dynamically.

### Implementation in the Project
JWT authentication is implemented using Passport strategies.

### Examples
- `JwtStrategy` handles:
  - Token validation
  - Payload extraction
  - Attaching user to request

### Benefits
- Flexible authentication system
- Easy to extend (e.g., OAuth in future)

---

## Decorator Pattern

### Description
Decorators are used to add metadata and behavior to classes and methods.

### Implementation in the Project
NestJS heavily relies on decorators.

### Examples
- `@Controller`, `@Post`, `@Get`
- `@UseGuards`
- `@Roles`
- `@CurrentUser`

### Benefits
- Cleaner and declarative code
- Reduced boilerplate
- Improved readability

---

## Modular Pattern (Feature-Based Modules)

### Description
The system is divided into independent modules, each representing a feature.

### Implementation in the Project
Each domain is implemented as a separate NestJS module.

### Examples
- AuthModule
- CitizenReportsModule
- IncidentsModule
- AlertsModule

### Benefits
- High cohesion
- Easy scaling
- Clear separation between features

---

## Benefits of Using Design Patterns

- Improved code organization
- Reduced coupling between components
- Easier maintenance and debugging
- Better scalability
- Alignment with real-world backend architecture practices

---

## Future Improvements

- Introduce CQRS pattern for separating read/write operations
- Use Factory Pattern for dynamic object creation (e.g., alerts)
- Apply Observer pattern for real-time event handling