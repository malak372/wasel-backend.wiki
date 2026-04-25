# 🌟 Bonus Features: GraphQL Integration

To enhance the flexibility of the "Wasel" system and provide a more efficient data-fetching mechanism for client applications, we integrated **GraphQL** alongside our standard REST APIs.

## Why GraphQL?
- **No Over-fetching:** Clients can request exactly the data they need and nothing more.
- **Strongly Typed Schema:** All queries are validated against a predefined schema.
- **Improved Performance:** Reduces the number of network requests by fetching related data in a single call.

## 🚀 GraphQL API Endpoints & Resolvers
The following resolvers have been implemented to handle core system entities:

### 1. Checkpoints Resolver
Allows users to query traffic checkpoints based on their current status or name.

**Query Example (Fetch Open Checkpoints):**
```graphql
query {
  checkpoints(status: "OPEN") {
    id
    name
    currentStatus
    latitude
    longitude
  }
}
2. Incidents Resolver
Provides real-time access to incidents. It supports a "recent" filter to fetch the latest updates.

Query Example (Fetch Recent High-Severity Incidents):

GraphQL
query {
  incidents(recent: true) {
    id
    title
    description
    severity
    status
    occurredAt
  }
}
3. Citizen Reports Resolver
Allows the system to retrieve reports submitted by specific users or filtered by status.

Query Example (Fetch User Specific Reports):

GraphQL
query {
  reports(userId: "389df5d0-f5ca-4245-8f94-918918918918") {
    id
    description
    status
    confidenceScore
    reportTime
  }

🛠️ How to Test
The GraphQL Playground is available at:
http://localhost:3000/graphql
}
