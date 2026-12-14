# SkillSphere Nexus

**Employee and Student Skill Management System using Angular, Spring Boot, and PostgreSQL**

SkillSphere Nexus is an enterprise web application designed to manage employee and student profiles, skill mappings, proficiency levels, assessments, automatic achievement certificates, learning resources, and competency frameworks in one unified platform. Existing employee, skill-catalog, assessment, framework, and external-certification workflows are seamlessly integrated with student self-service and MCQ assessment capabilities.

---

## Features

- **Employee & Student Management:** Distinct profiles, role separation (`HR_ADMIN`, `EMPLOYEE`, `STUDENT`), and self-service dashboards.
- **Skill Catalog & Mapping:** Maintain categorized skills, associate them with employees/students, and track verified proficiency.
- **MCQ Learning & Assessment Engine:** Question bank management, automated server-graded MCQ assessments, attempt limits, and submission immutability.
- **Automatic Achievement Certificates:** Auto-issuance of PDF certificates with embedded Unicode fonts upon passing verified assessments (threshold-based), featuring unique certificate numbers and cryptographic public verification tokens.
- **Competency Frameworks & Gap Analysis:** Measure verified skill proficiency against framework targets, calculate individual/organization readiness, and provide tailored learning resource recommendations.
- **Account Administration & Security Audit:** Activation/deactivation controls, audit logs, and safeguards preventing self-deactivation or disabling the last active HR admin.
- **Robust Security:** Stateless JWT authentication, Spring Security role-based access control (RBAC), and route guards.

---

## 🔐 Demo & Evaluation Login Credentials

The application is pre-configured with active accounts for testing all role-based dashboards:

| Portal / Role | Email / Username | Password | Access Scope |
| :--- | :--- | :--- | :--- |
| **HR Administrator** | `admin@skillsphere.com` | `admin123456789` | Full administrative dashboard, employee & student auditing, competency frameworks, course catalog, LMS sync, analytics. |
| **Employee Portal** | `employee@skillsphere.com` | `employee12345` | Employee self-service dashboard, career roadmap, certification registration & management, internal job postings. |
| **Student Portal** | `student@skillsphere.com` | `student12345` | Student learning dashboard, MCQ assessments, automated PDF achievement certificates, learning path tracking. |

> **Web Application URL**: [http://localhost:4200](http://localhost:4200)  
> **Backend REST API**: [http://localhost:8080](http://localhost:8080)

---


## Technology Stack

| Component | Technology |
|---|---|
| Frontend | Angular 20, TypeScript, SCSS |
| Backend | Java 25, Spring Boot 3 |
| Database | PostgreSQL (Production / Dev), H2 (Automated Test Isolation) |
| Security | Spring Security, JWT (JSON Web Token) |
| Database Migrations | Flyway (V1 - V4) |
| Document Generation | OpenPDF (TrueType Unicode Font Rendering) |
| Build Tools | Maven Wrapper (`mvnw`), npm |

---

## Project Structure

```text
skillsphere-nexus/
├── backend/     # Spring Boot (Java 25) REST API, Flyway migrations, tests
├── frontend/    # Angular 20 web app
├── LICENSE
└── README.md
```

---

## Roles & Access Control

| Role | Access Scope |
| --- | --- |
| `HR_ADMIN` | Full administrative control: employee & student provisioning, question bank & assessments, account status, organization analytics, certificate issuance/revocation. |
| `EMPLOYEE` | Employee-linked profile, skill mapping requests, assessment-taking workflow, gap reports, and personal certificates. |
| `STUDENT` | Dedicated student profile, skill catalog requests, MCQ assessment attempts, framework gap reports, learning recommendations, and personal certificates. |

> Only an HR administrator can create student accounts through `POST /api/auth/students`. The server strictly assigns the `STUDENT` role; client-supplied role values are ignored.

---

## Key Business Logic & Calculations

### Automatic Achievement Certificates
An authorized assessor creates an assessment and marks it `VERIFIED`. When a verified score meets or exceeds `CERTIFICATE_PASSING_PERCENTAGE` (default: 70%), a unique certificate and PDF are automatically generated and persisted.
- **Revocation:** HR admins can revoke certificates with an audited reason.
- **Verification:** Anyone can verify a certificate via a public token (`GET /api/certificates/verify/{token}`) without exposing private learner records.

### Skill Gap & Readiness Formula
Only verified proficiency contributes to readiness:
```text
Gap = max(0, required proficiency - current verified proficiency)
Readiness (%) = (sum(min(current verified proficiency, required proficiency)) / sum(required proficiency)) * 100
```
Missing and unverified skills contribute zero verified proficiency. Verified assessment scores are normalized to a 1–10 scale:
$$\text{level} = \text{clamp}\left(\lceil\text{score} \times 10 / \text{maxScore}\rceil, 1, 10\right)$$

---

## API Highlights

- **Student Administration & Self-Service**:
  - `POST /api/auth/students` — HR admin provisions student profile and account.
  - `GET /api/students/me`, `PUT /api/students/me` — Student personal profile management.
  - `GET /api/students/me/skills`, `POST /api/students/me/skills` — View and request skills.
- **Learning & Assessment Engine**:
  - `/api/admin/learning/**` — Assessment definitions, MCQ questions, and learning resources (HR Admin).
  - `GET /api/learning/assessments`, `POST /api/learning/assessments/{id}/attempts` — List eligible assessments and begin attempt.
  - `POST /api/learning/attempts/{id}/submit`, `GET /api/learning/attempts` — Submit graded attempts and view history.
- **Certificates**:
  - `GET /api/certificates` — Learner certificates (or all for HR Admin).
  - `GET /api/certificates/{id}/download` — Download official PDF certificate.
  - `PUT /api/certificates/{id}/revoke` — Revoke certificate (HR Admin).
  - `GET /api/certificates/verify/{token}` — Public minimal certificate verification.
- **Organization Analytics & Recommendations**:
  - `GET /api/admin/analytics/skill-gaps?frameworkId={id}` — Framework gap analytics.
  - `GET /api/learning/resources/recommendations?frameworkId={id}` — Targeted learning resource recommendations.

---

## Run the Project (no Docker, no database install)

### Install once
1. **JDK 22** make sure `java -version` shows 22
2. **Node.js 20 or newer** (`node -v`)
3. **Git**

### Start the backend (Terminal 1)

Windows:
```powershell
cd backend
.\mvnw.cmd spring-boot:run
```
Mac/Linux:
```bash
cd backend
./mvnw spring-boot:run
```
Wait for a line like `Started SkillServiceApplication`. The backend runs on http://localhost:8080.

By default it uses a built-in in-memory H2 database, so nothing else must be installed. Data resets when you stop the backend; the demo users are re-created on every start.

### Start the frontend (Terminal 2)
```bash
cd frontend
npm ci
npm start
```
Open http://localhost:4200 (the first start takes a minute).

### Login
| Role | Email | Password |
| --- | --- | --- |
| HR Admin | `admin@skillsphere.com` | `admin123456789` |

Other demo accounts are listed in the Demo Login table above, if present in your build.

### Optional: use PostgreSQL instead of H2
Create a database named `skillsphere_db`, then set these before starting the backend:
```powershell
$env:SPRING_PROFILES_ACTIVE = "postgres"
$env:DB_PASSWORD = "your_postgres_password"
$env:JWT_SECRET = "any-long-random-string-at-least-32-characters"
$env:INITIAL_ADMIN_USERNAME = "admin@skillsphere.com"
$env:INITIAL_ADMIN_PASSWORD = "admin123456789"
```
Optional variables: `DB_URL`, `DB_USERNAME` (default `postgres`), `CERTIFICATE_PASSING_PERCENTAGE` (default `70`), `SPRING_MAIL_*`.

### Tests
```bash
cd backend && ./mvnw test
cd frontend && npm run build
```

### Troubleshooting
- **Port in use:** free ports 8080 (backend) and 4200 (frontend).
- **Wrong Java version:** this project needs JDK 25.
- **Login fails:** make sure the backend finished starting before you log in.

---
