# Database Design

The system uses PostgreSQL with Prisma ORM.

## Main Tables

### Users
Stores user information.

### Routes
Stores route data and calculations.

### Incidents
Stores reported incidents.

### Incident Status History
Tracks status changes of incidents.

### Incident Categories
Defines types of incidents.

### Checkpoints
Stores route checkpoints.

### Checkpoint Status History
Tracks checkpoint updates.

### Alerts
Stores alert notifications.

### Alert Subscriptions
Manages user subscriptions for alerts.

### Citizen Reports
Stores reports submitted by users.

### Regions
Stores geographical regions.

### Report Votes
Tracks user votes on reports.

### Moderation Actions
Stores admin moderation actions.

### External API Logs
Logs requests to external APIs.

### Refresh Tokens
Handles authentication tokens.

## Relationships
- User → Reports (One-to-Many)
- Incident → Status History (One-to-Many)
- Route → Checkpoints (One-to-Many)