# MarketPulse – System Architecture

## 1. Project Overview

**MarketPulse** is a proposed AI-powered B2B sales and marketing intelligence platform. It is designed to help business teams organize company accounts and contacts, manage leads, understand website engagement, estimate buying intent, manage campaigns, and review sales and marketing performance.

The platform follows a MERN-style architecture:

- **Frontend:** React.js, JavaScript, HTML, CSS, and Tailwind CSS or Bootstrap
- **Backend:** Node.js and Express.js
- **Database:** MongoDB with Mongoose
- **Authentication:** JWT-based authentication and bcrypt password hashing
- **API communication:** REST APIs using Axios or Fetch
- **Real-time updates:** Socket.IO for notifications
- **Charts:** Recharts or Chart.js

> This document describes the intended system design. A feature should be considered implemented only after it is present and tested in the application.

## 2. High-Level Architecture

The application is divided into presentation, API, business-logic, data-access, and database layers.

```mermaid
flowchart TB
    U["Users: Admin, Sales Manager, Sales Representative, Marketing Manager"]
    FE["React.js Frontend"]
    ROUTER["React Router and UI Components"]
    HTTP["Axios / Fetch"]
    API["Node.js + Express.js REST API"]
    AUTH["JWT Authentication and Role Authorization"]
    CTRL["Routes, Controllers and Business Services"]
    ODM["Mongoose Data Access Layer"]
    DB[("MongoDB / MongoDB Atlas")]
    RT["Socket.IO Notification Service"]
    CHARTS["Recharts / Chart.js Analytics"]

    U --> FE
    FE --> ROUTER
    ROUTER --> HTTP
    HTTP <-->|HTTP Request / JSON Response| API
    API --> AUTH
    API --> CTRL
    CTRL --> ODM
    ODM <-->|Read / Write| DB
    CTRL <--> RT
    DB --> CHARTS
    CHARTS --> FE
```

### Layer responsibilities

| Layer | Responsibility |
|---|---|
| Presentation | Displays pages, forms, dashboards, tables, and charts |
| Routing and API client | Handles frontend navigation and sends HTTP requests |
| API | Exposes REST endpoints and validates incoming requests |
| Authentication and authorization | Verifies JWTs and checks user roles and permissions |
| Business logic | Applies company, lead, activity, scoring, and campaign rules |
| Data access | Uses Mongoose models to read and write MongoDB documents |
| Database | Stores users, companies, contacts, leads, activities, campaigns, tasks, and notifications |
| Real-time service | Delivers supported live notifications through Socket.IO |

## 3. User Roles and Access

After successful login, the backend verifies the user's identity and role. The frontend then displays the relevant dashboard, while the backend must also enforce permissions on protected API routes.

| Role | Main responsibilities |
|---|---|
| Admin | Manage users and roles, oversee company records, and access platform-level information |
| Sales Manager | Manage companies, contacts, leads, sales tasks, and sales analytics |
| Sales Representative | Work on assigned contacts, leads, and tasks; receive notifications |
| Marketing Manager | Manage campaigns, choose target accounts, and review campaign performance |

A hidden frontend menu is not a security boundary. Every protected operation must be authorized by the backend.

## 4. Complete Application Workflow

The following diagram combines the main user journey and business modules into one flow.

```mermaid
flowchart TD
    START(["Start: Open MarketPulse"]) --> FRONT["React.js Frontend"]
    FRONT --> LOGIN["Register / Login"]
    LOGIN --> API["Express.js API"]
    API --> VALIDATE["Validate credentials and password hash"]
    VALIDATE --> OK{"Credentials valid?"}
    OK -->|No| ERROR["Return error to frontend"]
    ERROR --> LOGIN
    OK -->|Yes| JWT["Issue JWT"]
    JWT --> ROLE["Verify token and user role"]
    ROLE --> DASH{"Select role dashboard"}

    DASH -->|Admin| ADMIN["Admin Dashboard"]
    DASH -->|Sales Manager| SM["Sales Manager Dashboard"]
    DASH -->|Sales Representative| SR["Sales Representative Dashboard"]
    DASH -->|Marketing Manager| MM["Marketing Manager Dashboard"]

    ADMIN --> USERS["User and Role Management"]
    ADMIN --> COMPANIES["Company Management"]
    SM --> COMPANIES
    SM --> CONTACTS["Contact Management"]
    SM --> LEADS["Lead Management"]
    SR --> CONTACTS
    SR --> LEADS
    SR --> TASKS["Tasks and Notifications"]
    MM --> CAMPAIGNS["Campaign Management"]

    COMPANIES --> COMPANYDATA["Company Profiles"]
    CONTACTS --> CONTACTDATA["Contact Records"]
    LEADS --> PIPELINE["Lead Pipeline and Status"]
    PIPELINE --> STAGES["New → Contacted → Qualified → Proposal → Negotiation → Converted / Lost"]

    VISITORS["Website Visitors"] --> TRACK["Activity Tracking"]
    TRACK --> EVENTS["Page Views, Pricing Views, Downloads, Form Submissions, Repeat Visits"]
    EVENTS --> SCORE["Buying-Intent Scoring"]
    SCORE --> INTENT["Normalize / Bound Score to 0–100"]
    INTENT --> CATEGORY{"Intent Category"}
    CATEGORY -->|0–39| LOW["Low Intent"]
    CATEGORY -->|40–69| MEDIUM["Medium Intent"]
    CATEGORY -->|70–100| HIGH["High Intent"]
    LOW --> UPDATE["Update Associated Company / Lead"]
    MEDIUM --> UPDATE
    HIGH --> UPDATE
    UPDATE --> PRIORITY["Prioritize Sales Opportunities"]
    PRIORITY --> ASSIGN["Create or Assign Sales Tasks"]
    PRIORITY --> AUDIENCE["Select Eligible Campaign Accounts"]
    ASSIGN --> TASKS
    AUDIENCE --> CAMPAIGNS

    CAMPAIGNS --> TARGET["Select Target Companies"]
    TARGET --> RUN["Manage Campaign"]
    RUN --> PERFORMANCE["Record Campaign Performance"]

    USERS --> DB[("MongoDB")]
    COMPANYDATA --> DB
    CONTACTDATA --> DB
    STAGES --> DB
    EVENTS --> DB
    RUN --> DB
    TASKS --> DB

    DB --> ANALYTICS["Analytics and Reporting"]
    PERFORMANCE --> ANALYTICS
    ANALYTICS --> DASHBOARD["Charts, Reports and Dashboard"]
    DASHBOARD --> END(["End: Data-Informed Business Decisions"])
```

## 5. Main Functional Modules

### 5.1 Authentication and User Management

- Register and log in users.
- Hash passwords with bcrypt; never store plain-text passwords.
- Issue and verify JWTs for authenticated requests.
- Protect private routes and enforce role-based permissions.
- Support logout by clearing the client token/session; if token revocation is required, implement an appropriate server-side strategy.

### 5.2 Company / Account Management

Maintain company profiles with fields such as:

- Company name and website
- Industry and location
- Employee count and company size
- Revenue range
- Account status
- Buying-intent score

Support the required create, read, update, and delete operations, along with search, filtering, sorting, and pagination where implemented.

### 5.3 Contact and Lead Management

Contacts represent people associated with companies. Leads represent potential sales opportunities and should be linked to the relevant company and, where applicable, contact.

Suggested lead stages:

1. New
2. Contacted
3. Qualified
4. Proposal
5. Negotiation
6. Converted or Lost

### 5.4 Website Activity Tracking

Record relevant engagement events, for example:

- Homepage visit
- Product page visit
- Pricing page visit
- Brochure download
- Contact form submission
- Repeat visit

Each activity record should capture enough context to associate the event with a known company or visitor when that association is available and permitted. Avoid storing unnecessary personal data.

### 5.5 Buying-Intent Scoring

The documented initial scoring weights are:

| Activity | Points |
|---|---:|
| Homepage visit | +5 |
| Product page visit | +10 |
| Pricing page visit | +20 |
| Brochure download | +15 |
| Contact form submission | +30 |
| Repeated visits | +10 |

The raw activity points are aggregated and then bounded or normalized to a score from 0 to 100.

| Score range | Intent level |
|---|---|
| 0–39 | Low |
| 40–69 | Medium |
| 70–100 | High |

The implementation should define the aggregation window, repeat-visit rules, duplicate-event handling, and exact normalization formula. These details are necessary to make scores consistent and prevent repeated events from inflating scores indefinitely.

### 5.6 Campaign Management

- Create and update marketing campaigns.
- Select target companies/accounts.
- Maintain campaign-to-account associations.
- Record campaign activity and performance.
- Make campaign results available to analytics.

### 5.7 Tasks and Notifications

- Create and assign follow-up tasks.
- Track task status and ownership.
- Store notifications for users.
- Use Socket.IO for real-time delivery where configured; persist important notifications in MongoDB so they remain available after reconnecting.

### 5.8 Analytics and Reporting

Aggregate relevant company, contact, lead, activity, campaign, and task data. Present business metrics through dashboards, charts, and reports using Recharts or Chart.js.

## 6. Database Design

The proposed MongoDB collections are:

| Collection | Purpose |
|---|---|
| Users | User profile, login credentials hash, and role |
| Companies | Company/account profile and intent score |
| Contacts | People associated with companies |
| Leads | Sales opportunities, owner, company/contact references, and stage |
| Activities | Website and engagement event records |
| Campaigns | Campaign details, status, and dates |
| CampaignAccounts | Relationship between campaigns and target companies |
| Tasks | Assigned work, due dates, owner, and status |
| Notifications | Notification recipient, message, read status, and timestamp |

### Suggested entity relationships

```mermaid
erDiagram
    USERS ||--o{ LEADS : owns
    USERS ||--o{ TASKS : assigned_to
    USERS ||--o{ NOTIFICATIONS : receives
    COMPANIES ||--o{ CONTACTS : has
    COMPANIES ||--o{ LEADS : associated_with
    CONTACTS ||--o{ LEADS : associated_with
    COMPANIES ||--o{ ACTIVITIES : generates
    CAMPAIGNS ||--o{ CAMPAIGN_ACCOUNTS : targets
    COMPANIES ||--o{ CAMPAIGN_ACCOUNTS : included_in
    LEADS ||--o{ TASKS : may_generate
```

These are logical relationships. In MongoDB, they may be represented using document references or embedded subdocuments depending on access patterns. Add indexes for frequently queried fields after reviewing actual query patterns.

## 7. API and Backend Design

Organize backend code by feature so that routes, controllers, validation, and business logic remain maintainable.

Example endpoint groups (illustrative; align paths and methods with the actual implementation):

| Resource | Example endpoints | Purpose |
|---|---|---|
| Authentication | `POST /api/auth/register`, `POST /api/auth/login` | Register and authenticate |
| Users | `GET /api/users`, `GET /api/users/:id` | Manage users, subject to role permissions |
| Companies | `GET /api/companies`, `POST /api/companies`, `PUT /api/companies/:id`, `DELETE /api/companies/:id` | Company CRUD |
| Contacts | `GET /api/contacts`, `POST /api/contacts` | Contact management |
| Leads | `GET /api/leads`, `POST /api/leads`, `PATCH /api/leads/:id` | Lead pipeline |
| Activities | `POST /api/activities`, `GET /api/activities` | Record and retrieve activities |
| Campaigns | `GET /api/campaigns`, `POST /api/campaigns` | Campaign management |
| Tasks | `GET /api/tasks`, `POST /api/tasks`, `PATCH /api/tasks/:id` | Task management |
| Analytics | `GET /api/analytics/overview` | Dashboard metrics |

Recommended request lifecycle:

1. Receive the HTTP request.
2. Validate input and request parameters.
3. Authenticate the user where required.
4. Authorize the user's role and resource access.
5. Execute controller and business-service logic.
6. Read or write data through Mongoose.
7. Return a consistent JSON response and appropriate HTTP status.

## 8. Security and Reliability Considerations

- Store password hashes, never plain-text passwords.
- Keep JWT secrets and database credentials in environment variables.
- Validate and sanitize request data on the server.
- Apply authentication and role/resource authorization to protected endpoints.
- Use HTTPS in production.
- Configure CORS for trusted frontend origins.
- Add rate limiting to authentication and other sensitive endpoints.
- Avoid exposing secrets, password hashes, or unnecessary personal information in API responses and logs.
- Handle database errors and invalid IDs safely.
- Use pagination for potentially large lists.
- Validate Socket.IO connections and authorize notification rooms.
- Back up the database and define retention rules for activity data.

## 9. Deployment View

A typical deployment can use:

- React frontend hosted on a static hosting platform.
- Node.js / Express API hosted on a server or application hosting platform.
- MongoDB Atlas or a managed MongoDB deployment.
- Environment-based configuration for API URLs, database connection strings, JWT secrets, and allowed origins.

The frontend communicates with the backend over HTTPS. The backend communicates with MongoDB through Mongoose. Socket.IO uses an authenticated real-time connection where enabled.

## 10. Future Enhancements

The following are optional enhancements and should not be treated as existing functionality until developed and tested:

- AI-generated company activity summaries
- AI sales assistant
- Natural-language company and lead search
- Advanced predictive intent scoring
- AI-assisted campaign generation

## 11. Development and Verification Notes

Before marking a module complete, verify its frontend flow, API behavior, database persistence, authorization rules, and error handling. Keep this architecture document synchronized with the actual repository structure and implemented features.

---

**Project:** MarketPulse – AI-Powered B2B Sales & Marketing Intelligence Platform  
**Architecture style:** MERN-based layered application with REST APIs and optional real-time notifications  
