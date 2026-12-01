# SYNCORA
### Collaborative Document Editing System Using Optimistic Concurrency Control

**Collaborate. Version. Resolve.**

Syncora is a collaborative document editing system designed to allow multiple users to work on shared documents while maintaining data consistency through **Optimistic Concurrency Control (OCC)**.

The project aims to detect concurrent modifications, prevent unintended overwriting of changes, maintain document version history, and support conflict management.

---

## 1. Project Overview

In traditional document editing systems, multiple users may attempt to update the same document simultaneously. Without proper concurrency management, one user's changes may unintentionally overwrite another user's work.

Syncora addresses this challenge using Optimistic Concurrency Control.

The system is designed to:
- Allow users to create and manage documents.
- Support collaborative document editing.
- Maintain document version history.
- Detect conflicting updates.
- Prevent lost updates through version validation.
- Maintain transaction and conflict records.

## 2. Project Objectives

1. Develop a collaborative document management platform.
2. Implement Optimistic Concurrency Control.
3. Maintain consistency during simultaneous document updates.
4. Provide document version tracking.
5. Design a user-friendly interface.
6. Integrate a relational database with a REST API backend.

## 3. Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js |
| Frontend tooling | Vite |
| Styling | Tailwind CSS |
| Backend | Python, FastAPI |
| Database | MySQL |
| ORM | SQLAlchemy |
| Database driver | PyMySQL |
| API documentation | Swagger UI / OpenAPI |
| Version Control | Git and GitHub |

## 4. System Architecture

The planned architecture follows a three-layer structure:

```text
                 SYNCORA
                    |
          React Frontend (Vite)
                    |
               REST APIs
                    |
            FastAPI Backend
                    |
             SQLAlchemy ORM
                    |
              MySQL Database
                    |
        OCC and Version Management
```

## 5. Core Modules

### User Management
- User registration and authentication.
- User-specific document access.
- Document permissions.

### Document Management
- Create documents.
- View and retrieve documents.
- Edit and save documents.
- Manage shared documents.

### Version History
- Maintain historical document versions.
- Track changes and timestamps.
- Identify the user responsible for updates.
- Support version comparison and restoration (planned).

### Optimistic Concurrency Control
The central feature of Syncora.

The intended workflow:

1. A user retrieves a document with its current version number.
2. The user makes modifications.
3. The backend checks whether the document version is still current.
4. If the version matches, the update is accepted.
5. If another user has already updated the document, a conflict is detected.
6. The system prevents the stale update from overwriting newer content.

Example:

```text
Initial Document Version: 1

User A reads Version 1
User B reads Version 1

User A saves changes
Version becomes 2

User B attempts to save Version 1

Backend detects version mismatch
Update rejected as a conflict
```

This mechanism is intended to prevent lost updates.

## 6. Project Structure

The expected repository organization is:

```text
SYNCORA/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   └── AppRoutes.jsx
│   ├── package.json
│   └── ...
│
├── backend/
│   ├── main.py
│   ├── database.py
│   ├── models.py
│   ├── schemas.py
│   ├── requirements.txt
│   └── .env.example
│
├── database/
│   ├── 01_create_database.sql
│   ├── 02_create_tables.sql
│   ├── 03_insert_sample_data.sql
│   ├── 04_constraints_indexes.sql
│   └── 05_occ_test_queries.sql
│
├── .gitignore
└── README.md
```

Note: This is the intended organizational structure. Check the actual repository before creating or moving files.

## 7. Current Development Status

### Completed Foundations

- React and Vite frontend setup.
- Tailwind CSS configuration.
- Login interface.
- Dashboard interface.
- Application routing.
- Version History interface.
- MySQL database setup.
- Database connection from FastAPI successfully established.

### Under Development

- SQLAlchemy models.
- Backend API implementation.
- User authentication.
- Document CRUD operations.
- Persistent version history.
- Frontend-backend integration.
- OCC implementation.
- Concurrent editing and conflict resolution.

**Important:** The interfaces and database connection are foundations, not proof that the complete application functionality is operational.

## 8. Installation and Setup

### Prerequisites

- Python 3.10 or later.
- Node.js and npm.
- MySQL Server.
- MySQL Workbench.
- Git.

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd SYNCORA
```

### Step 2: Setup Frontend

```bash
cd frontend
npm install
npm run dev
```

Open the local Vite URL displayed in the terminal, normally:

```text
http://localhost:5173
```

### Step 3: Setup Backend

Open a separate terminal:

```bash
cd backend

python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file using `.env.example` as a reference.

Example configuration:

```env
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=YOUR_MYSQL_PASSWORD
DB_NAME=syncora_db
```

Start FastAPI:

```bash
uvicorn main:app --reload
```

Open API documentation:

```text
http://127.0.0.1:8000/docs
```

### Step 4: Database Setup

1. Start MySQL Server.
2. Open MySQL Workbench.
3. Create or select the `syncora_db` database.
4. Execute the project's SQL initialization scripts in the appropriate order.
5. Verify the database tables and relationships.

## 9. Database

Database name:

```text
syncora_db
```

The database design covers the following entities:

- Users
- Documents
- Document versions
- Transactions
- Conflict records
- Document access and permissions

Refer to the actual SQL initialization scripts for the authoritative table names, columns, relationships and constraints.

## 10. Testing Strategy

The project will be evaluated through:

- User authentication testing.
- Document creation and retrieval testing.
- Document update testing.
- Version history testing.
- Concurrent update testing.
- OCC version mismatch testing.
- Conflict detection testing.
- Database transaction testing.
- Frontend-backend integration testing.

## 11. Future Scope

- Real-time collaboration using WebSockets.
- Advanced conflict resolution.
- Document version comparison.
- Document restoration.
- User activity tracking.
- Improved permission management.
- Scalable deployment.

## 12. Team Collaboration

This project is being developed collaboratively.

Team members should:
- Understand the project architecture.
- Work on separate modules.
- Follow consistent naming conventions.
- Test changes before merging.
- Document new APIs and database changes.
- Avoid committing environment secrets.

## 13. Security Notice

Never commit:
- `.env` files.
- Database passwords.
- API keys.
- Authentication secrets.
- Personal credentials.

Use `.env.example` containing placeholder values for configuration sharing.

## 14. Project Goal

The ultimate goal of Syncora is to demonstrate a functional collaborative document editing platform with reliable version management and Optimistic Concurrency Control.

**SYNCORA – Collaborate. Version. Resolve.**
