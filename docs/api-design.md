# API Design

## 1. Purpose

This document defines the planned HTTP API for Civic Infrastructure Intelligence.

The API will allow the React frontend to communicate with the FastAPI backend and access application functionality.

It will support citizen reporting, incident management, officer operations, team recommendations, resolution tracking, and analytical information.

The API design will be refined during implementation as the database and business rules are finalized.

## 2. API Technology

The backend API will use:

- FastAPI for endpoint development.
- HTTP for client-server communication.
- JSON for request and response data.
- Pydantic for request and response validation.
- PostgreSQL for persistent data storage.
- JWT-based authentication for protected endpoints.

The API will use a versioned prefix:

`/api/v1`

This will allow the API to evolve in the future without immediately breaking existing frontend integrations.

## 3. API Design Principles

The API will follow these principles:

- Use clear and consistent endpoint names.
- Use appropriate HTTP methods.
- Validate all incoming data.
- Return consistent response formats.
- Use authentication for protected operations.
- Enforce role-based permissions.
- Avoid exposing internal database details.
- Separate API request handling from business logic.
- Return useful error messages without exposing sensitive information.
- Support pagination and filtering for large result lists.
- Preserve original citizen reports.
- Keep automated recommendations separate from human-confirmed decisions.

## 4. Authentication and Authorization

The API will support the following user roles:

### Citizen
Can submit reports, view their own reports, view permitted incident information, and submit feedback.

### Officer
Can review incidents, manage assignments, update statuses, and record resolution information within their authorized department.

### Administrator
Can manage departments, teams, routing configuration, and system-level incident information.

Authentication will use JWT access tokens.

Protected endpoints will require an authorization header:

`Authorization: Bearer <access_token>`

The backend will verify the token and user role before allowing protected operations.

## 5. Standard Response Format

Successful responses will return JSON.

Example:

```json
{
  "success": true,
  "message": "Report created successfully",
  "data": {
    "id": "report-uuid",
    "category": "pothole",
    "status": "submitted"
  }
}
```

List endpoints may include pagination information.

Example:

```json
{
  "success": true,
  "data": [],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total": 0
  }
}
```

Error responses will use a consistent structure.

Example:

```json
{
  "success": false,
  "message": "Invalid request",
  "errors": [
    {
      "field": "latitude",
      "message": "Latitude must be within the valid range"
    }
  ]
}
```

The exact response schemas will be implemented using Pydantic.

## 6. Authentication Endpoints

### 6.1 Register

**Method:** POST

**Endpoint:** `/api/v1/auth/register`

**Purpose:** Create a new citizen account.

Example request:

```json
{
  "name": "Example Citizen",
  "email": "citizen@example.com",
  "password": "example-password"
}
```

Expected behavior:

- Validate name, email, and password.
- Check that the email is not already registered.
- Hash the password.
- Create the user with the citizen role by default.
- Return the created user information without exposing the password hash.

### 6.2 Login

**Method:** POST

**Endpoint:** `/api/v1/auth/login`

**Purpose:** Authenticate a user and issue an access token.

Example request:

```json
{
  "email": "citizen@example.com",
  "password": "example-password"
}
```

Example response:

```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "access_token": "token-value",
    "token_type": "bearer"
  }
}
```

### 6.3 Get Current User

**Method:** GET

**Endpoint:** `/api/v1/auth/me`

**Purpose:** Return the profile of the authenticated user.

Authentication required.

## 7. Report Endpoints

### 7.1 Submit a Report

**Method:** POST

**Endpoint:** `/api/v1/reports`

**Purpose:** Submit a new civic infrastructure report.

Authentication required: Citizen.

Example request:

```json
{
  "category": "pothole",
  "description": "A large pothole is causing vehicles to swerve near the college entrance.",
  "latitude": 26.123456,
  "longitude": 83.123456,
  "severity": 4,
  "image_url": null
}
```

Expected behavior:

- Validate the category, description, coordinates, and optional fields.
- Associate the report with the authenticated citizen.
- Store the report.
- Trigger or schedule incident matching.
- Create a new incident or associate the report with an existing incident according to the matching and review rules.
- Calculate or update incident priority.
- Recommend a responsible department.
- Return the saved report and relevant incident information.

The initial implementation may process these steps synchronously. Background processing can be considered if performance or workflow requirements justify it.

### 7.2 Get My Reports

**Method:** GET

**Endpoint:** `/api/v1/reports/me`

**Purpose:** Retrieve reports submitted by the authenticated citizen.

Optional query parameters:

- `page`
- `page_size`
- `category`
- `created_after`
- `created_before`

### 7.3 Get a Report

**Method:** GET

**Endpoint:** `/api/v1/reports/{report_id}`

**Purpose:** Retrieve report details.

Access will be restricted according to ownership and user role.

### 7.4 Get Reports for an Incident

**Method:** GET

**Endpoint:** `/api/v1/incidents/{incident_id}/reports`

**Purpose:** Retrieve the individual reports associated with an incident.

Officer and administrator access will be available. Citizen access will follow the project's privacy rules.

## 8. Incident Endpoints

### 8.1 List Incidents

**Method:** GET

**Endpoint:** `/api/v1/incidents`

**Purpose:** Retrieve incidents with filtering and pagination.

Optional query parameters:

- `page`
- `page_size`
- `category`
- `status`
- `department_id`
- `priority_min`
- `priority_max`
- `sort_by`
- `sort_order`

Officer and administrator access will be required for the full management listing.

### 8.2 Get Incident Details

**Method:** GET

**Endpoint:** `/api/v1/incidents/{incident_id}`

**Purpose:** Retrieve incident details.

The response may include:

- Incident category and description.
- Location.
- Current status.
- Priority score and explanation.
- Supporting report count.
- Department recommendation or assignment.
- Current team assignment.
- Status history.

### 8.3 Update Incident Details

**Method:** PATCH

**Endpoint:** `/api/v1/incidents/{incident_id}`

**Purpose:** Update permitted incident information.

Officer and administrator access required.

The backend will validate which fields may be changed and maintain relevant history.

## 9. Duplicate Detection Endpoints

### 9.1 Get Candidate Matches

**Method:** GET

**Endpoint:** `/api/v1/reports/{report_id}/matches`

**Purpose:** Retrieve candidate incidents that may match a report.

Officer or administrator access required.

The response may include:

- Candidate incident identifier.
- Similarity score.
- Geographic distance.
- Category match.
- Text similarity.
- Match explanation.
- Review status.

### 9.2 Review a Candidate Match

**Method:** POST

**Endpoint:** `/api/v1/matches/{match_id}/review`

**Purpose:** Accept or reject a candidate duplicate association.

Officer or administrator access required.

Example request:

```json
{
  "decision": "accept",
  "remarks": "The report describes the same pothole."
}
```

Expected behavior:

- Validate the review decision.
- Verify the report and incident.
- Associate the report with the incident if accepted.
- Preserve the original report.
- Record the reviewer and review time.
- Update relevant incident information.

The backend will prevent invalid or conflicting associations.

## 10. Priority and Department Endpoints

### 10.1 Get Priority Assessment

**Method:** GET

**Endpoint:** `/api/v1/incidents/{incident_id}/priority`

**Purpose:** Retrieve an incident's priority score and explanation.

The response may contain:

- Total priority score.
- Score range.
- Factor contributions.
- Last calculation time.

### 10.2 Recalculate Priority

**Method:** POST

**Endpoint:** `/api/v1/incidents/{incident_id}/priority/recalculate`

**Purpose:** Recalculate the incident priority using the configured scoring rules.

Officer or administrator access required.

### 10.3 Get Department Recommendation

**Method:** GET

**Endpoint:** `/api/v1/incidents/{incident_id}/department-recommendation`

**Purpose:** Retrieve the recommended department for an incident.

The response may include:

- Department identifier.
- Department name.
- Matching category or routing rule.
- Recommendation explanation.

## 11. Department and Team Endpoints

### 11.1 List Departments

**Method:** GET

**Endpoint:** `/api/v1/departments`

**Purpose:** Retrieve configured departments.

### 11.2 Create Department

**Method:** POST

**Endpoint:** `/api/v1/departments`

**Purpose:** Create a department.

Administrator access required.

### 11.3 List Teams

**Method:** GET

**Endpoint:** `/api/v1/teams`

**Purpose:** Retrieve repair teams.

Optional query parameters:

- `department_id`
- `availability_status`
- `skill`

### 11.4 Get Team Recommendation

**Method:** GET

**Endpoint:** `/api/v1/incidents/{incident_id}/team-recommendation`

**Purpose:** Retrieve suitable repair-team recommendations for an incident.

Officer or administrator access required.

The response may include:

- Team identifier and name.
- Required skill match.
- Availability.
- Workload.
- Distance estimate.
- Suitability score.
- Recommendation explanation.

The endpoint will recommend teams rather than automatically dispatch them.

## 12. Assignment Endpoints

### 12.1 Assign a Team

**Method:** POST

**Endpoint:** `/api/v1/incidents/{incident_id}/assignments`

**Purpose:** Assign a team to an incident.

Officer or administrator access required.

Example request:

```json
{
  "team_id": "team-uuid",
  "remarks": "Team selected after reviewing the recommendation."
}
```

Expected behavior:

- Verify the incident and team.
- Check team suitability and availability rules.
- Create the assignment record.
- Update relevant incident information.
- Record the assigning user.
- Maintain assignment history.

### 12.2 Get Incident Assignments

**Method:** GET

**Endpoint:** `/api/v1/incidents/{incident_id}/assignments`

**Purpose:** Retrieve assignment history for an incident.

## 13. Status and Resolution Endpoints

### 13.1 Update Incident Status

**Method:** PATCH

**Endpoint:** `/api/v1/incidents/{incident_id}/status`

**Purpose:** Update incident status.

Officer or administrator access required.

Example request:

```json
{
  "status": "in_progress",
  "remarks": "Repair work has started."
}
```

Expected behavior:

- Validate the requested status transition.
- Verify the user's permissions.
- Update the incident's current status.
- Add a status history record.
- Return the updated incident status.

### 13.2 Get Status History

**Method:** GET

**Endpoint:** `/api/v1/incidents/{incident_id}/history`

**Purpose:** Retrieve the incident's status and activity history.

### 13.3 Submit Resolution Evidence

**Method:** POST

**Endpoint:** `/api/v1/incidents/{incident_id}/resolution`

**Purpose:** Record repair completion information.

Officer or administrator access required.

The request may include:

- Resolution notes.
- Evidence image reference.
- Completion timestamp.

The backend will record the resolution and update incident status according to the configured workflow.

### 13.4 Submit Feedback

**Method:** POST

**Endpoint:** `/api/v1/incidents/{incident_id}/feedback`

**Purpose:** Allow an eligible citizen to submit feedback regarding the incident.

Example request:

```json
{
  "rating": 4,
  "comment": "The road repair appears to be complete.",
  "is_resolved_confirmed": true
}
```

### 13.5 Request Reopening

**Method:** POST

**Endpoint:** `/api/v1/incidents/{incident_id}/reopen-request`

**Purpose:** Allow an eligible citizen to report that an incident appears unresolved.

The backend will record the request and allow an authorized officer to review it.

## 14. Analytics Endpoints

### 14.1 Summary Dashboard

**Method:** GET

**Endpoint:** `/api/v1/analytics/summary`

**Purpose:** Provide overall incident statistics.

Possible metrics:

- Total incidents.
- Open incidents.
- Resolved incidents.
- High-priority incidents.
- Overdue incidents.
- Average resolution time.

Administrator access required.

### 14.2 Incidents by Category

**Method:** GET

**Endpoint:** `/api/v1/analytics/incidents-by-category`

**Purpose:** Return category-wise incident statistics.

### 14.3 Incidents by Area

**Method:** GET

**Endpoint:** `/api/v1/analytics/incidents-by-area`

**Purpose:** Return geographical incident summaries for maps and hotspot analysis.

### 14.4 Resolution Trends

**Method:** GET

**Endpoint:** `/api/v1/analytics/resolution-trends`

**Purpose:** Return resolution and recurrence information over a selected period.

Analytics will be calculated from stored prototype data. The system will not assume that reporting volume directly represents the true number of infrastructure problems in an area.

## 15. Error Handling

The API will use appropriate HTTP status codes.

| Status Code | Meaning |
|---|---|
| 200 | Request completed successfully |
| 201 | Resource created successfully |
| 400 | Invalid request or business rule violation |
| 401 | Authentication required or invalid |
| 403 | User lacks permission |
| 404 | Resource not found |
| 409 | Conflict with existing data or state |
| 422 | Request validation failed |
| 500 | Unexpected server error |

Errors will return structured responses.

Sensitive internal information, database credentials, and stack traces will not be exposed to clients.

## 16. API Security

The backend will:

- Authenticate protected requests.
- Enforce role-based authorization.
- Verify report ownership where applicable.
- Restrict officer actions to authorized departments when required.
- Validate all incoming request data.
- Protect password and token handling.
- Validate uploaded files.
- Avoid exposing sensitive personal information.
- Prevent unauthorized assignment and status changes.

## 17. API Development Phases

### Phase 1: Foundation
- Authentication endpoints.
- Current-user endpoint.
- Basic report creation and retrieval.

### Phase 2: Incident Management
- Incident listing and detail endpoints.
- Report-to-incident association.
- Status update and history endpoints.

### Phase 3: Decision Support
- Duplicate match endpoints.
- Priority assessment.
- Department recommendation.

### Phase 4: Resource Management
- Department and team endpoints.
- Team recommendation.
- Assignment management.

### Phase 5: Resolution and Analytics
- Resolution evidence.
- Feedback and reopening.
- Analytics endpoints.

## 18. Expected Outcome

The API will provide a consistent communication interface between the frontend and backend.

It will support the complete planned workflow of Civic Infrastructure Intelligence, from report submission through incident management, prioritization, team recommendation, resolution tracking, and analytics.
