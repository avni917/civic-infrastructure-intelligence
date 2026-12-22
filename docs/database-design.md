# Database Design

## 1. Purpose

This document describes the planned PostgreSQL database structure for Civic Infrastructure Intelligence.

The database will store the information required to manage users, citizen reports, infrastructure incidents, departments, repair teams, assignments, status history, and feedback.

The design will support the distinction between individual citizen reports and the underlying infrastructure incidents they describe.

The initial database will be designed for a working prototype using sample or synthetic data.

## 2. Database Technology

The project will use PostgreSQL as its relational database management system.

The backend will interact with the database using SQLAlchemy.

Alembic will be used to manage database schema migrations as the project evolves.

The database design will prioritize:

- Data integrity.
- Clear relationships between entities.
- Avoidance of unnecessary duplicate data.
- Support for incident tracking and historical records.
- Efficient retrieval and filtering.
- Future extension of decision-support functionality.

## 3. Core Data Model

The main entities are:

- Users
- Reports
- Incidents
- Incident-Report Relationships
- Departments
- Teams
- Team Skills
- Assignments
- Incident Status History
- Feedback
- Duplicate Match Reviews

## 4. Entity Descriptions

### 4.1 Users

Stores user account information.

Planned fields:

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| name | VARCHAR | User's display name |
| email | VARCHAR | Unique email address |
| password_hash | VARCHAR | Securely hashed password |
| role | ENUM or VARCHAR | citizen, officer, admin |
| is_active | BOOLEAN | Whether account is active |
| created_at | TIMESTAMP | Account creation time |
| updated_at | TIMESTAMP | Last update time |

The role will control access to protected backend functionality.

Passwords will never be stored in plaintext.

### 4.2 Reports

Stores individual submissions made by citizens.

Planned fields:

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| submitted_by | UUID | Foreign key to users |
| category | VARCHAR | Type of civic issue |
| description | TEXT | Citizen's issue description |
| latitude | DECIMAL | Geographic latitude |
| longitude | DECIMAL | Geographic longitude |
| image_url | VARCHAR, nullable | Location of uploaded image |
| severity | INTEGER, nullable | Optional reported severity |
| created_at | TIMESTAMP | Submission time |
| updated_at | TIMESTAMP | Last update time |

A report represents one citizen submission.

Multiple reports may describe the same underlying infrastructure problem.

The report record will be preserved even when it is associated with an existing incident.

### 4.3 Incidents

Stores the underlying civic infrastructure problems managed by the system.

Planned fields:

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| category | VARCHAR | Main issue category |
| title | VARCHAR | Short incident title |
| description | TEXT | Incident summary |
| latitude | DECIMAL | Representative latitude |
| longitude | DECIMAL | Representative longitude |
| status | VARCHAR | Current incident status |
| priority_score | DECIMAL | Calculated priority score |
| priority_factors | JSONB | Explanation of score components |
| department_id | UUID, nullable | Recommended or assigned department |
| created_at | TIMESTAMP | Incident creation time |
| updated_at | TIMESTAMP | Last update time |
| resolved_at | TIMESTAMP, nullable | Resolution time |

An incident represents one underlying infrastructure problem rather than an individual citizen submission.

Its representative location may be refined as additional reports are associated with it.

Priority scores may be recalculated when relevant incident information changes.

### 4.4 Incident Reports

Connects individual reports to incidents.

Planned fields:

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| incident_id | UUID | Foreign key to incidents |
| report_id | UUID | Foreign key to reports |
| linked_at | TIMESTAMP | Time of association |
| match_method | VARCHAR | How the association was made |

This relationship allows multiple reports to belong to one incident.

Each report should be associated with no more than one active incident in the initial system.

The relationship will preserve the original report while allowing incident-level management.

### 4.5 Departments

Stores the departments responsible for different categories of civic infrastructure issues.

Planned fields:

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| name | VARCHAR | Department name |
| description | TEXT | Department responsibilities |
| is_active | BOOLEAN | Whether department is active |
| created_at | TIMESTAMP | Creation time |

Department-category mappings will be maintained through configurable application rules or a future dedicated mapping table.

The prototype will use sample department data.

### 4.6 Teams

Stores repair team information.

Planned fields:

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| department_id | UUID | Foreign key to departments |
| name | VARCHAR | Team name |
| availability_status | VARCHAR | Available, busy, unavailable |
| current_workload | INTEGER | Number of active assignments |
| home_latitude | DECIMAL, nullable | Approximate starting location |
| home_longitude | DECIMAL, nullable | Approximate starting location |
| is_active | BOOLEAN | Whether team is active |
| created_at | TIMESTAMP | Creation time |

Team availability and workload will initially use sample or manually maintained data.

Actual municipal workforce information will not be assumed to be available.

### 4.7 Team Skills

Stores skills associated with repair teams.

Planned fields:

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| team_id | UUID | Foreign key to teams |
| skill_name | VARCHAR | Skill supported by the team |

Examples of skills include road repair, drainage maintenance, electrical maintenance, and water supply repair.

This table will support team suitability recommendations.

### 4.8 Assignments

Stores team assignments or allocation recommendations.

Planned fields:

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| incident_id | UUID | Foreign key to incidents |
| team_id | UUID | Foreign key to teams |
| assigned_by | UUID, nullable | Officer or administrator |
| assignment_status | VARCHAR | Recommended, assigned, completed, cancelled |
| recommendation_score | DECIMAL, nullable | Suitability score |
| recommendation_factors | JSONB, nullable | Explanation of recommendation |
| assigned_at | TIMESTAMP, nullable | Assignment time |
| completed_at | TIMESTAMP, nullable | Completion time |

The system will distinguish between a team recommendation and an actual assignment.

A recommendation will not automatically dispatch a real repair team.

### 4.9 Incident Status History

Stores historical status changes.

Planned fields:

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| incident_id | UUID | Foreign key to incidents |
| changed_by | UUID | Foreign key to users |
| previous_status | VARCHAR, nullable | Previous status |
| new_status | VARCHAR | New status |
| remarks | TEXT, nullable | Reason or explanation |
| created_at | TIMESTAMP | Time of status change |

This table will preserve the history of an incident instead of overwriting all previous status information.

### 4.10 Feedback

Stores citizen feedback regarding incident resolution.

Planned fields:

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| incident_id | UUID | Foreign key to incidents |
| submitted_by | UUID | Foreign key to users |
| rating | INTEGER, nullable | Optional satisfaction rating |
| comment | TEXT, nullable | Feedback message |
| is_resolved_confirmed | BOOLEAN | Whether citizen confirms resolution |
| created_at | TIMESTAMP | Submission time |

Feedback will support the resolution verification and reopening workflow.

### 4.11 Duplicate Match Reviews

Stores uncertain duplicate-match suggestions that require review.

Planned fields:

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| report_id | UUID | Newly submitted report |
| candidate_incident_id | UUID | Possible matching incident |
| similarity_score | DECIMAL | Match score |
| match_factors | JSONB | Explanation of match |
| review_status | VARCHAR | Pending, accepted, rejected |
| reviewed_by | UUID, nullable | Officer or administrator |
| reviewed_at | TIMESTAMP, nullable | Review time |
| created_at | TIMESTAMP | Record creation time |

This table will allow the system to preserve uncertain matches for human review.

## 5. Entity Relationships

The planned relationships are:

- One user can submit many reports.
- One incident can contain many reports.
- Each report can be linked to one incident in the initial system.
- One department can manage many teams.
- One department can be responsible for many incidents.
- One team can have many skills.
- One incident can have assignment records over time.
- One incident can have many status history records.
- One incident can receive feedback from multiple citizens.
- One report can have multiple candidate duplicate-match records.

## 6. Relationship Overview

```text
USERS
  |
  | submits
  v
REPORTS
  |
  | associated through
  v
INCIDENT_REPORTS
  |
  v
INCIDENTS
  |
  |-------------------- DEPARTMENTS
  |
  |-------------------- ASSIGNMENTS ---- TEAMS
  |                                         |
  |                                         v
  |                                    TEAM_SKILLS
  |
  |-------------------- STATUS_HISTORY
  |
  |-------------------- FEEDBACK
  |
  |-------------------- DUPLICATE_MATCH_REVIEWS
```

## 7. Incident Status Lifecycle

The initial incident workflow will use the following statuses:

- submitted
- under_review
- assigned
- in_progress
- resolved
- reopened
- rejected

The backend will enforce permitted status transitions.

For example:

- submitted → under_review
- under_review → assigned
- assigned → in_progress
- in_progress → resolved
- resolved → reopened
- reopened → under_review
- under_review → rejected

The exact transitions will be refined during implementation.

Status changes will be recorded in the incident status history table.

## 8. Data Integrity Rules

The database and backend will enforce the following rules:

- Every report must belong to a valid user.
- Every incident must have a valid category and location.
- Reports and incidents must have valid geographical coordinates.
- A report must not be associated with multiple active incidents.
- An assignment must reference a valid incident and team.
- A team must belong to a valid department.
- Priority scores must be within the configured range.
- Status values must belong to the defined lifecycle.
- Feedback must reference a valid incident and user.
- User email addresses must be unique.
- Deletion of historical records must not silently destroy important incident history.

## 9. Indexing and Query Considerations

Indexes will be added where they improve common queries.

Potential indexes include:

- User email.
- Report submission time.
- Report category.
- Incident status.
- Incident priority score.
- Incident category.
- Department identifier.
- Assignment status.
- Incident location for geographical queries.

PostgreSQL geographical extensions may be considered if more advanced spatial queries are required.

The initial version may use latitude and longitude fields with application-level distance calculations.

## 10. Data Storage and Privacy

The database will store only information required for the prototype.

Passwords will be stored as hashes.

Images will initially be stored outside the relational database, with their storage references saved in the report record.

Sensitive credentials and database connection details will be kept in environment variables.

Sample or synthetic data will be used for demonstrations where real municipal data is unavailable.

## 11. Database Implementation Strategy

The database will be implemented incrementally.

### Phase 1
Users, reports, incidents, and incident-report relationships.

### Phase 2
Departments, teams, skills, and assignments.

### Phase 3
Status history, feedback, and duplicate-match reviews.

### Phase 4
Indexes, constraints, migrations, testing, and performance improvements.

## 12. Expected Outcome

The database will provide a consistent data foundation for Civic Infrastructure Intelligence.

It will support the preservation of individual reports, incident-level management, explainable prioritization, department and team recommendations, resolution tracking, and analytics.
