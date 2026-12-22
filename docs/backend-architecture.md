# Backend Architecture

## 1. Purpose

This document describes the planned backend architecture of Civic Infrastructure Intelligence.

The backend will provide the application logic, data management, authentication, incident processing, and decision-support functionality required by the platform.

It will serve as the communication layer between the frontend, database, and computational modules.

The architecture is designed for a student-developed prototype that can be built incrementally, tested independently, and extended without unnecessary complexity.

## 2. Backend Objectives

The backend shall:

- Provide APIs for citizens, municipal officers, and administrators.
- Store and retrieve civic reports and incidents.
- Manage users, roles, departments, and repair teams.
- Maintain the relationship between individual reports and underlying incidents.
- Identify potentially duplicate reports.
- Calculate explainable incident priority scores.
- Recommend responsible departments.
- Recommend suitable repair teams based on defined constraints.
- Track incident assignments, status changes, and resolution evidence.
- Provide data for geographical visualization and analytical dashboards.
- Integrate selected C algorithms and optional machine-learning modules when required.
- Maintain data integrity, security, and testability.

## 3. Architectural Approach

The initial backend will follow a modular monolithic architecture.

A modular monolith means that the backend will run as one application while keeping its responsibilities divided into separate modules.

This approach is preferred over microservices because the project is being developed by a small team and does not initially require independently deployed services.

The backend will use:

- Python as the primary backend programming language.
- FastAPI for API development.
- PostgreSQL for persistent data storage.
- SQLAlchemy for database interaction.
- Alembic for database schema migrations.
- Pydantic for request and response validation.
- JWT-based authentication for protected API access.
- Python modules for business logic and decision-support services.
- C for selected algorithm implementations.
- scikit-learn for optional machine-learning experiments.

Technology choices may be revised during development if a simpler or more suitable alternative is identified.

## 4. High-Level Architecture

The planned system consists of the following layers:

### 4.1 Frontend Layer

The React frontend will provide interfaces for:

- Citizens submitting and tracking reports.
- Officers reviewing incidents and managing assignments.
- Administrators managing departments, teams, and system-level information.

The frontend will communicate with the backend through HTTP APIs using JSON data.

### 4.2 API Layer

The API layer will be implemented using FastAPI.

Its responsibilities include:

- Receiving HTTP requests.
- Validating request data.
- Authenticating users.
- Checking user permissions.
- Calling the appropriate application service.
- Returning structured responses.
- Handling errors consistently.

API routes will not contain complex business logic or direct algorithm implementations.

### 4.3 Application Service Layer

The service layer will contain the main application logic.

Planned services include:

#### Authentication Service
Handles registration, login, password verification, token generation, and user access rules.

#### Report Service
Creates, retrieves, and manages individual citizen reports.

#### Incident Service
Creates and manages incidents and maintains the association between reports and incidents.

#### Duplicate Detection Service
Identifies potentially related reports using geographical distance, issue category, and text similarity.

The service will initially produce candidate matches. Uncertain matches will be reviewed rather than automatically merged.

#### Priority Service
Calculates an incident priority score using configurable factors such as safety risk, severity, recurrence, supporting report count, and waiting time.

The score will be explainable and will not be treated as a guaranteed measure of real-world urgency.

#### Department Routing Service
Recommends a responsible department using configurable issue-category mappings.

#### Resource Allocation Service
Recommends suitable repair teams using requirements such as team skills, availability, workload, and distance.

The initial version will use a transparent rule-based or heuristic approach.

#### Status and Resolution Service
Manages incident status transitions, assignment history, repair notes, resolution evidence, feedback, and reopening requests.

#### Analytics Service
Provides aggregated information about incident categories, locations, priority levels, resolution time, overdue incidents, and recurring problems.

### 4.4 Data Access Layer

The data access layer will manage communication between application services and PostgreSQL.

It will:

- Execute database queries.
- Create and retrieve records.
- Update records using controlled operations.
- Maintain relationships between entities.
- Support database transactions.
- Avoid duplicating database access logic across API routes.

SQLAlchemy will be used to manage database operations.

### 4.5 Database Layer

PostgreSQL will store persistent application data, including:

- Users and roles.
- Civic reports.
- Infrastructure incidents.
- Report-to-incident relationships.
- Departments.
- Repair teams and team skills.
- Assignments.
- Incident status history.
- Feedback and resolution records.
- Duplicate-match review records.

Database constraints and transactions will be used to protect data consistency.

### 4.6 Algorithm and Intelligence Layer

The backend will include selected computational modules.

Planned components include:

- Priority queue for managing high-priority incidents.
- Geographical distance calculations.
- Duplicate candidate scoring.
- Priority score calculation.
- Department recommendation rules.
- Repair-team suitability scoring.
- Graph-based shortest-path calculation where useful.

Selected algorithms may be implemented in C and integrated with Python through a suitable interface such as a compiled shared library.

The initial application will use Python implementations or straightforward baseline logic where appropriate. C integration will be introduced only after the corresponding functionality works and can be tested.

### 4.7 Optional Machine Learning Layer

Machine learning is an optional extension rather than a prerequisite for the backend.

Possible tasks include:

- Text-based civic issue category classification.
- Estimation of incident resolution time.
- Identification of incidents with a higher likelihood of recurrence.

Any model will be evaluated against a simple baseline and will provide recommendations rather than making unreviewable decisions.

## 5. Planned Backend Directory Structure

```text
backend/
├── app/
│   ├── main.py
│   │
│   ├── core/
│   │   ├── config.py
│   │   ├── security.py
│   │   └── exceptions.py
│   │
│   ├── database/
│   │   ├── connection.py
│   │   └── base.py
│   │
│   ├── models/
│   │   ├── user.py
│   │   ├── report.py
│   │   ├── incident.py
│   │   ├── department.py
│   │   ├── team.py
│   │   ├── assignment.py
│   │   ├── status_history.py
│   │   └── feedback.py
│   │
│   ├── schemas/
│   │   ├── auth.py
│   │   ├── user.py
│   │   ├── report.py
│   │   ├── incident.py
│   │   ├── team.py
│   │   └── feedback.py
│   │
│   ├── api/
│   │   └── routes/
│   │       ├── auth.py
│   │       ├── reports.py
│   │       ├── incidents.py
│   │       ├── departments.py
│   │       ├── teams.py
│   │       ├── assignments.py
│   │       ├── feedback.py
│   │       └── analytics.py
│   │
│   ├── services/
│   │   ├── auth_service.py
│   │   ├── report_service.py
│   │   ├── incident_service.py
│   │   ├── duplicate_service.py
│   │   ├── priority_service.py
│   │   ├── routing_service.py
│   │   ├── allocation_service.py
│   │   ├── status_service.py
│   │   └── analytics_service.py
│   │
│   ├── algorithms/
│   │   ├── priority_queue.py
│   │   ├── distance.py
│   │   └── team_selection.py
│   │
│   └── tests/
│
├── migrations/
├── requirements.txt
├── .env.example
└── README.md
```

This is a planned structure. Files will be added as their corresponding modules are implemented.

## 6. Main Backend Workflow

When a citizen submits a report:

1. The frontend sends the report to the backend through an API request.
2. FastAPI validates the request and authenticates the user.
3. The report service checks the submission and stores it in PostgreSQL.
4. The incident service identifies relevant existing incidents.
5. The duplicate detection service evaluates possible matches.
6. The report is associated with an existing incident or a new incident is created, depending on the matching result and review rules.
7. The priority service calculates or updates the incident priority.
8. The department routing service recommends the responsible department.
9. The incident becomes available for officer review.
10. Officers can assign a team and update the incident status.
11. Status history and resolution evidence are recorded.
12. Analytics services use the stored data to provide dashboard summaries and geographical insights.

## 7. Security and Data Integrity

The backend will implement:

- Password hashing using a secure password-hashing algorithm.
- Authentication for protected endpoints.
- Role-based authorization.
- Input validation.
- Controlled status transitions.
- Database constraints and transactions.
- Safe configuration management using environment variables.
- Validation of uploaded image type and size.
- Protection against unauthorized modification of reports and incidents.

Sensitive credentials and environment configuration will not be committed to the repository.

## 8. Development Strategy

The backend will be developed incrementally.

### Phase 1: Foundation
Set up FastAPI, configuration, database connection, and basic API functionality.

### Phase 2: Core Data Management
Implement authentication, users, reports, incidents, and basic retrieval operations.

### Phase 3: Incident Intelligence
Implement report-to-incident association, duplicate candidate detection, priority scoring, and department routing.

### Phase 4: Operational Management
Implement departments, teams, assignments, status history, and resolution tracking.

### Phase 5: Advanced Functionality
Integrate selected C algorithms, maps-related APIs, analytics, and optional ML.

### Phase 6: Evaluation
Test security, data integrity, business logic, algorithm correctness, and end-to-end workflows.

## 9. Architectural Principles

- Prefer a simple and maintainable architecture.
- Keep API routes separate from business logic.
- Keep database access separate from application services.
- Preserve original citizen reports even when they are associated with a common incident.
- Make automated recommendations explainable.
- Allow human review for uncertain or important decisions.
- Implement core functionality before advanced algorithms or ML.
- Design the backend for future extension without introducing unnecessary complexity.

## 10. Expected Outcome

The expected backend will provide a reliable API-driven foundation for Civic Infrastructure Intelligence.

It will support the full workflow of report submission, incident organization, priority assessment, department and team recommendation, resolution tracking, and analytical reporting using controlled sample data.
