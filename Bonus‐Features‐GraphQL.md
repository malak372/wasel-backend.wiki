# 🌟 Bonus Feature: GraphQL Integration

To enhance the flexibility and efficiency of the Wasel backend system, GraphQL was implemented alongside the existing REST APIs as a read-optimized layer.

---

## Why GraphQL?

The integration of GraphQL provides several advantages:

* **No Over-fetching**: Clients request only the required fields
* **Single Request Fetching**: Multiple resources can be retrieved in one query
* **Strongly Typed Schema**: All queries are validated
* **Better Performance**: Reduces number of API calls

---

## Implementation Details

GraphQL was implemented using NestJS GraphQLModule.

### Resolvers Implemented

Custom resolvers were created for the following entities:

* **Incidents**
* **Checkpoints**
* **Citizen Reports**

All resolvers are combined and registered in a unified GraphQL module configuration.

---

## System Design

* GraphQL is used for **read operations only**
* REST APIs are still used for **write operations (POST, PATCH, DELETE)**
* This ensures:

  * Simplicity in mutations
  * Flexibility in queries

---

## Example Queries

### 1. Crisis Management

Retrieve the most recent open incidents:

```graphql
query {
  incidents(status: "open", recent: true) {
    title
    severity
    description
    occurredAt
  }
}
```

**Result:**
Returns the latest open incidents sorted from newest to oldest.

---

### 2. User Trust Verification

Retrieve approved reports for a specific user:

```graphql
query {
  reports(userId: "USER_ID_HERE", status: "approved") {
    description
    confidenceScore
    status
  }
}
```

**Result:**
Filters reports by user and approval status.

---

### 3. Regional Status

Retrieve incidents in a specific region:

```graphql
query {
  incidents(regionId: "REGION_ID_HERE") {
    title
    status
    latitude
    longitude
  }
}
```

**Result:**
Returns incidents with location data for a given region.

---

### 4. Checkpoint Search (Partial Match)

Search for checkpoints by name:

```graphql
query {
  checkpoints(name: "Huwara") {
    id
    name
    currentStatus
  }
}
```

**Result:**
Supports case-insensitive partial matching.

---

### 5. Full System Query

Retrieve all core system data in a single request:

```graphql
query {
  incidents {
    id
    title
    severity
    status
    occurredAt
  }

  checkpoints {
    id
    name
    currentStatus
    latitude
    longitude
  }

  reports {
    id
    description
    status
    confidenceScore
    reportTime
  }
}
```

**Result:**
Combines multiple resources in one query.

---

## Summary

* GraphQL was successfully integrated as a **bonus feature**
* Implemented resolvers:

  * Incident Resolver
  * Checkpoint Resolver
  * Report Resolver
* All resolvers are connected through a centralized GraphQL module
* Provides a flexible and efficient alternative to REST for data retrieval

---



🛠️ How to Test
The GraphQL Playground is available at:
http://localhost:3000/graphql
}
