# External API Integration

## Overview
The system integrates with external APIs to enhance functionality, especially for route estimation and contextual data enrichment.

These integrations are isolated within dedicated service logic to ensure flexibility, reliability, and maintainability.

---

## Maps / Routing API

### Purpose
Used to calculate routes between two locations.

### Usage in the System
- Endpoint: `POST /api/v1/routes/estimate`
- Calculates:
  - Distance
  - Estimated travel time
  - Route metadata

### Behavior
- Sends request to external routing service
- Receives route data
- Transforms response into internal format
- Returns processed route to the client

---

## Weather API

### Purpose
Used to retrieve weather conditions that may affect route estimation or mobility decisions.

### Usage in the System
- Enriches route or incident-related data
- Helps provide better decision-making context

---

## Error Handling & Reliability

The system handles external API failures using:

- Timeout handling
- Graceful error responses
- Retry logic (optional/future improvement)

This ensures system stability even if external services fail.

---

## Logging (ExternalApiLogs Table)

All external API interactions are logged in the database.

### Stored Data
- Service name (Maps / Weather)
- Request payload
- Response payload
- Status (success / failure)
- Timestamp

### Purpose
- Debugging
- Monitoring API performance
- Auditing system behavior

---

## Benefits of External Integration

- Provides real-time data
- Improves route accuracy
- Enhances user experience
- Enables smarter decision making

---

## Design Considerations

- External APIs are isolated (Adapter Pattern)
- System does not depend directly on raw API responses
- Responses are transformed into internal models

---

## Future Improvements

- Add caching (e.g., Redis) to reduce API calls
- Implement rate limiting for external APIs
- Add fallback providers (backup APIs)