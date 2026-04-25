# 🚀 Wasel API Documentation & Testing (Apidog)

This document outlines the structure, endpoints, and testing procedures for the **Wasel Backend API**. We used **Apidog** to provide a professional interface for documenting and testing our RESTful services.

---

## 🔐 Environment & Authentication Management
To ensure security and efficiency during testing, we implemented **Environment Variables** in Apidog:

* **Automated Token Handling:** We used an Environment to store `accessToken` and `refreshToken` automatically after a successful login.
* **Variable Injection:** Instead of hardcoding credentials, we use placeholders like `{{accessToken}}` in the Authorization headers for all protected routes.
* **Global BaseURL:** The API Base URL is managed as a variable to allow seamless switching between Localhost and Production environments.

---

## 🛠️ Detailed API Endpoints

### 1. 🛡️ Authentication & User Management (`Auth`)
Handles user identity and secure session management.
* **POST** `/api/v1/auth/register`: Create a new citizen or admin account.
* **POST** `/api/v1/auth/login`: Authenticate users and return JWT tokens (Access/Refresh).
* **Token Management:** Specialized endpoints to refresh expired sessions using `refreshToken`.
* **Profile:** * **GET** `/api/v1/profile`: Retrieve the currently logged-in user's information.

<img width="808" height="613" alt="Image" src="https://github.com/user-attachments/assets/9dcb003a-54b6-42e7-affb-3f5b4d068f8c" />

### 2. 🚨 Incidents Management
The core module for managing road closures and events.
* **GET** `/api/v1/incidents`: Fetch all active incidents with support for complex filtering.
* **POST** `/api/v1/incidents`: Submit a new incident (Admin/Authorized only).
* **PATCH** `/api/v1/incidents/:id`: Update details or status of an existing incident.
* **Queries:** Specialized endpoints for advanced incident searching and statistical data.

### 3. 🚧 Checkpoints
Monitoring the status of gates and crossings.
* **Public Access:**
    * **GET** `/api/v1/checkpoints`: Retrieve all checkpoints.
    * **GET** `/api/v1/checkpoints/:id`: Get detailed info for a specific location.
* **Status Management:**
    * **GET** `/api/v1/checkpoints/status-history`: View historical data of status changes.
    * **PATCH** `/api/v1/checkpoints/status`: Update real-time status (Open, Closed, or Crowded).

### 4. 📢 Citizen Reports
Crowdsourced data from the community.
* **POST** `/api/v1/reports`: Submit a new report from a citizen's location.
    * **Body Description:** Requires `latitude`, `longitude`, `description`, and `categoryId`.
* **Voting System:**
    * **POST** `/api/v1/reports/vote`: Upvote or downvote reports to verify accuracy.

<img width="971" height="706" alt="Image" src="https://github.com/user-attachments/assets/0f0e76ec-9313-4ec1-90d2-5fc2fed54752" />

### 5. 🔔 Alerts & Notifications System
The Alerts module is designed to provide real-time updates and historical logs of important system notifications.

* *GET* /api/v1/alerts: Retrieves a list of all system alerts. 
    * *Filtering:* Supports filtering by alert type or priority level.
* *GET* /api/v1/alerts/:id: Fetches detailed information about a specific alert.
* *POST* /api/v1/alerts: Used by the system or administrators to trigger a new alert for users.
* *Database Synchronization:* This module is directly linked to the alerts table in Supabase, ensuring that every notification is logged with a unique id and timestamp.


---
## 🧪 Request Body & Header Validation
Every endpoint documented in our Wiki includes a strict definition of the *Request Body*:

* *Header Configuration:* All protected endpoints (like posting a report or alert) automatically include:
    * Content-Type: application/json
    * Authorization: Bearer {{accessToken}}
* *Body Schemas:* We defined exact JSON structures. For example, when creating a report, the API expects a verified JSON object containing geographic coordinates and a category ID to maintain data consistency in the database

## 🧪 Testing and Validation
For every request, we defined a clear **Request Body** and **Expected Response**:

1.  **Schema Validation:** We documented every field (e.g., `latitude` as a Float) to ensure data integrity.
2.  **Visual Debugging:** Using Apidog's "Request" tab, we can verify JSON payloads and headers before execution.
3.  **Real-time Response:** We capture and document successful `200 OK` or `201 Created` responses to serve as a guide for frontend integration.

---

