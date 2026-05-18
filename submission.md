# Atomquest - Goal Setting & Tracking Portal Submission

## 1. Live / Hosted Demo URL
**[Insert Your Hosted Vercel/Render URL Here]**

> **Note to Judges:** The application uses a local SQLite database for 100% cost optimization. All mock data is pre-seeded on the first load for immediate testing.

---

## 2. Source Code Repository
**[Insert Your GitHub Repository URL Here]**

---

## 3. Login Credentials & Demo Instructions
To ensure a frictionless evaluation experience and avoid login issues, we implemented a **Mock Login Switcher** directly in the top-right navigation bar of the application. 

You can instantly switch between the three required user journeys:
1. **Alice (Employee):** Use to create a Goal Sheet, validate weightage rules, and log quarterly check-ins.
2. **Bob (Manager):** Use to review pending goals, test inline editing, approve goals, and view team progress.
3. **Charlie (Admin):** Use to view the real-time Analytics Dashboard, push Shared Departmental Goals, and view the secure Audit Logs.

---

## 4. Architecture Diagram
Our solution leverages a unified, serverless architecture using **Next.js (App Router)** and **SQLite** to perfectly satisfy the "Cost Optimisation" evaluation parameter while maintaining high performance and data integrity.

```mermaid
graph TD
    %% User Personas
    Employee((Employee))
    Manager((Manager L1))
    Admin((Admin / HR))

    %% Frontend & UI
    subgraph "Frontend (Next.js React Server Components)"
        UI[Glassmorphism UI<br/>Vanilla CSS]
        Dash[Role-Based Dashboards]
        Val[Client-Side Validations]
    end

    %% Backend & API
    subgraph "Backend (Next.js API Routes)"
        Auth[Mock Auth Context]
        GoalsAPI[/api/goals]
        CheckinAPI[/api/checkins]
        AdminAPI[/api/admin/*]
    end

    %% Database Layer
    subgraph "Local Storage (Zero Cost)"
        SQLite[(SQLite Database)]
        DB_Users[Users Table]
        DB_Goals[Goals Table]
        DB_Checkins[CheckIns Table]
        DB_Audit[AuditLogs Table]
        DB_Templates[SharedGoalTemplates]
        
        SQLite --- DB_Users
        SQLite --- DB_Goals
        SQLite --- DB_Checkins
        SQLite --- DB_Audit
        SQLite --- DB_Templates
    end

    %% Flow
    Employee -->|Creates Goals / Logs Actuals| UI
    Manager -->|Approves Goals / Views Team| UI
    Admin -->|Pushes Shared Goals / Views Analytics| UI
    
    UI --> Dash
    UI --> Val
    Dash <--> Auth
    
    Dash <--> GoalsAPI
    Dash <--> CheckinAPI
    Dash <--> AdminAPI
    
    GoalsAPI <--> SQLite
    CheckinAPI <--> SQLite
    AdminAPI <--> SQLite
```

### Key Architectural Choices:
- **Unified Full-Stack (Next.js):** Eliminates the need for separate frontend and backend hosting.
- **SQLite (better-sqlite3):** Provides full relational database capabilities (Transactions, Foreign Keys) with zero cloud hosting costs.
- **Vanilla CSS Modules:** We avoided utility libraries like Tailwind CSS to deliver a highly optimized, hand-crafted Enterprise SaaS aesthetic.
