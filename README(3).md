# United Schools of Kashmir

> Connecting Schools — Empowering Futures

A web-based education portal for schools across Kashmir, with a shared public interface and a proposed school-scoped academic administration system.

## Overview

United Schools of Kashmir (USK) provides a common entry point for students, parents, teachers and school administrators to discover schools, access academic services and stay informed about institutional activities. The project addresses the fragmentation of school information across independent websites and communication channels by establishing a consistent interface for admissions, examinations, results, notices and student services.

The current implementation is a static, multi-page frontend. Its longer-term design is a multi-tenant application in which schools can manage their own records and publish information without exposing another institution's private data.

**Development status:** Frontend prototype. Authentication, application APIs, persistent storage and school-level administration are proposed, not implemented in the documented frontend.

## Project context

School communities often need to consult separate channels for admissions, examination schedules, results, notices and documents. USK is intended to give these services a consistent entry point without requiring every participating school to build an independent portal. The project is a software initiative; institutional adoption and live integrations are not claimed.

The development approach is intentionally incremental: establish the interface in HTML and CSS, introduce JavaScript for interaction and data-driven rendering, then implement the backend, database and school-level permissions. The initial frontend can be reviewed independently of the eventual technology choices.

| Audience | Intended use |
| --- | --- |
| Students | Access examination information, published results, notices, documents and academic history. |
| Parents and guardians | Discover schools, follow admissions and read public announcements; access a linked child's private records only if authorised. |
| Teachers and staff | Maintain assigned academic records and publish information within their school. |
| School administrators | Manage admissions, student registration, staff, academic sessions and institutional content. |
| Platform administrators | Onboard schools, manage platform settings and oversee operations without unrestricted access to private student records. |

## Contents

- [Homepage and navigation](#homepage-and-navigation)
- [Functional scope](#functional-scope)
- [Architecture](#architecture)
- [Data model](#data-model)
- [API design](#api-design)
- [Repository structure](#repository-structure)
- [Getting started](#getting-started)
- [Security and privacy](#security-and-privacy)
- [Testing and acceptance criteria](#testing-and-acceptance-criteria)
- [Deployment and operations](#deployment-and-operations)
- [Development roadmap](#development-roadmap)
- [Contributing](#contributing)

## Homepage and navigation

The current homepage is the starting point for the platform. The source on the repository's `main` branch includes the following sections:

| Section | Current interface |
| --- | --- |
| Header | USK branding, logo, tagline, Home / About / Schools / Contact navigation and search icon. The navigation anchors are placeholders. |
| Academic services | Admissions, Examinations, Results and Student Portal shortcuts with SVG icons. |
| About USK | Project introduction and accompanying image. |
| Upcoming Events | Event list containing placeholder empty-state text; no live event feed. |
| Service panel | USK Mail, Jobs, Tenders, Admissions and Student Portal labels. |
| Notices & Announcements | Notifications, General Notices, Admissions and Student Registration categories. |
| Institutional resources | School Directory, Student Academic History, Syllabus & Statuses and Contact USK labels. |
| Footer | Contact information placeholders, institutional links and quick access to academic services. |

The broader notice-board concept includes audience-specific General, Student, Staff and Jobs categories; these are planned refinements, not the exact category labels currently rendered in the source. Search, notice expansion, mail, jobs and tenders are not verified operational services. Mail and tenders in particular require separate scope decisions before implementation.

## Functional scope

| Domain | Current frontend | Target capability |
| --- | --- | --- |
| Public portal | Homepage and navigation | Searchable school directory and institutional profiles |
| Admissions | Service entry point | Applications, status tracking and school-level review |
| Examinations | Service entry point | Exam schedules and assessment management |
| Results | Service entry point | Controlled result publication and student access |
| Student services | Portal entry point | Student profiles, enrolments and academic records |
| Notices and events | Homepage sections | School-specific and platform-wide publishing |
| Administration | Administrative page directory | School management, user roles and audit history |
| Student registration and academic history | Homepage resource labels | Registration, session-wise enrolment and historical records |
| Forms and documents | Part of original product scope | Published forms and access-controlled academic documents |
| Syllabus and academic status | Homepage resource label | School/session-specific curriculum and permitted status information |
| Jobs, tenders and USK Mail | Homepage service labels | Requirements to be defined; not part of the initial academic backend |

A service link or directory in the current source does not imply that its associated business workflow is operational.

### Target user journeys

- **School discovery:** browse the public directory, open a school profile and find published information or admission requirements.
- **Admission:** select a school and academic session, submit the required information and documents, and track a review decision. An approved admission may create a student enrolment after school verification.
- **Student services:** authenticate, select the appropriate school context, and access personal profile, examination schedule, published results and academic history.
- **Academic administration:** authorised staff manage assigned records; a designated publisher validates and releases results. Students cannot see drafts.
- **School communication:** authorised staff prepare notices and events, select audience and publication visibility, and publish or archive content.

These are proposed workflows, not walkthroughs of the static prototype. Fee collection, attendance, payroll and a full email system are outside the initial defined scope.

## Architecture

### 1. Current implementation

The frontend follows a static multi-page architecture. The browser renders HTML documents and CSS directly, without a framework-specific runtime or build pipeline for the documented homepage. Academic service links connect the public homepage to dedicated pages.

```mermaid
flowchart TD
    B[Web browser] --> H[index.html]
    H --> N[Public navigation]
    H --> Q[Academic service shortcuts]
    H --> E[Notices and events]
    H --> F[About and footer]
    H --> L[Institutional resource labels]
    Q --> A[admin/admission.html]
    Q --> X[admin/examination.html]
    Q --> R[admin/results.html]
    Q --> S[admin/students.html]
    C[styles.css] -. Presentation .-> H
    I[images/] -. Assets .-> H
```

The `admin/`, `student/` and `pages/` directories organise frontend content. They are not security boundaries. The service paths above represent homepage link targets; the functionality behind each link has not been independently verified for this revision.

### 2. Target system architecture

The proposed architecture uses a **modular monolith with school-scoped data access**. A single deployable backend contains independently organised business modules, rather than introducing distributed services before they are needed.

```mermaid
flowchart TB
    subgraph Clients[Client applications]
        PUBLIC[Public portal]
        STUDENT[Student and guardian portal]
        STAFF[School administration]
    end

    subgraph App[Application backend - modular monolith]
        API[HTTP API and request validation]
        ACCESS[Authentication, authorization and school context]
        subgraph Modules[Domain modules]
            ID[Identity and memberships]
            SCH[Schools and enrolments]
            ADM[Admissions]
            EX[Examinations and results]
            CMS[Notices and events]
            DOC[Documents]
        end
        DATA[School-scoped data access]
        AUDIT[Audit logging]
    end

    subgraph Storage[Persistence]
        DB[(Relational database)]
        OBJ[(Private object storage)]
    end

    PUBLIC -->|HTTPS| API
    STUDENT -->|HTTPS| API
    STAFF -->|HTTPS| API
    API --> ACCESS
    ACCESS --> ID & SCH & ADM & EX & CMS & DOC
    ID & SCH & ADM & EX & CMS & DOC --> DATA
    DATA --> DB
    DOC -->|Authorised file access| OBJ
    ACCESS --> AUDIT
    EX --> AUDIT
    ADM --> AUDIT
    AUDIT --> DB
```

Public routes may permit anonymous requests for explicitly published information. Private routes require an authenticated identity and permission checks before accessing domain operations. Database access takes place through the backend. Private file transfers may use short-lived, narrowly scoped storage URLs issued by the backend after authorisation.

#### Architectural decisions

| Decision | Rationale |
| --- | --- |
| Modular monolith | Keeps deployment, debugging and transactional workflows simple while preserving domain boundaries. |
| Shared relational database | Supports structured academic records, referential integrity and transactional updates. PostgreSQL is a suitable candidate. |
| School as tenant boundary | Allows a single installation to serve multiple institutions while isolating school-specific data. |
| Role-based permissions | Separates platform administration, school administration, staff and student responsibilities. |
| Private document storage | Keeps sensitive files outside public asset directories and static hosting. |
| Versioned HTTP API | Decouples frontend development from backend implementation and allows future clients. |

The backend language, framework, hosting provider and authentication implementation have not been selected in this document. PostgreSQL and private object storage are design recommendations rather than existing dependencies.

### Frontend evolution

The existing HTML/CSS interface is the baseline. JavaScript should first provide functional navigation, accessible disclosure controls, validation, and explicit loading, empty and error states. Once the backend is available, service clients can replace static content with API responses. A frontend framework can be evaluated later if shared state, routing and component reuse justify it; none is required for the current prototype.

```mermaid
flowchart LR
    UI[Pages and reusable UI] --> STATE[Interaction and view state]
    STATE --> CLIENT[API client]
    CLIENT -->|HTTPS| API[Application API]
    API --> CLIENT
    CLIENT --> STATE
```

This is the proposed frontend direction, not a description of JavaScript modules in the current source.

### 3. Application boundaries

| Module | Owns |
| --- | --- |
| Identity and access | User identity, school membership, roles and permission evaluation |
| Schools and enrolments | School profiles, academic sessions, student records and enrolment history |
| Admissions | Applications, review decisions and conversion to enrolments |
| Academic assessment | Examinations, subjects, marks and result publication |
| Content | Notices, events, visibility and publication state |
| Documents | File metadata, access checks and controlled retrieval |
| Audit | Records of sensitive administrative actions and security events |

Domain modules should expose explicit operations rather than modifying each other's records arbitrarily. For example, approving an admission can invoke an enrolment operation inside a database transaction; the admission module should not independently duplicate student records.

### 4. School isolation and access model

A user can belong to more than one school through a membership record. The backend resolves the requested school and validates the user's membership and permissions for every private operation. A client-supplied school identifier is never sufficient proof of access.

```mermaid
flowchart LR
    REQ[Incoming private request] --> AUTH{Valid identity?}
    AUTH -->|No| DENY[Reject request]
    AUTH -->|Yes| TENANT[Resolve school context]
    TENANT --> ROLE{Membership and permission valid?}
    ROLE -->|No| DENY
    ROLE -->|Yes| RESOURCE{Resource belongs to school?}
    RESOURCE -->|No| DENY
    RESOURCE -->|Yes| SERVICE[Execute domain operation]
    SERVICE --> STORE[(Scoped persistence)]
```

| Role | Proposed permissions |
| --- | --- |
| Public visitor | Read explicitly published school information, notices and events. |
| Student | Read permitted personal academic records and published results. |
| Parent / guardian | Read public information and, if private access is introduced, only records for explicitly verified linked students. |
| Teacher / staff | Perform assigned academic or content operations within an authorised school. |
| School administrator | Manage authorised institutional records, memberships and publication workflows. |
| Platform administrator | Manage schools and platform configuration; access to private school records requires separately defined privileges. |

## Data model

The following logical model describes the proposed persistent records and their relationships. It is not a database migration or a representation of an existing schema.

```mermaid
erDiagram
    SCHOOL ||--o{ MEMBERSHIP : has
    USER ||--o{ MEMBERSHIP : holds
    SCHOOL ||--o{ STUDENT : registers
    USER o|--o| STUDENT : optionally_links
    SCHOOL ||--o{ ACADEMIC_SESSION : defines
    STUDENT ||--o{ ENROLMENT : has
    ACADEMIC_SESSION ||--o{ ENROLMENT : includes
    SCHOOL ||--o{ ADMISSION : receives
    ACADEMIC_SESSION ||--o{ ADMISSION : targets
    ACADEMIC_SESSION ||--o{ EXAMINATION : schedules
    SCHOOL ||--o{ SUBJECT : offers
    EXAMINATION ||--o{ RESULT : contains
    ENROLMENT ||--o{ RESULT : earns
    SUBJECT ||--o{ RESULT : evaluates
    SCHOOL ||--o{ NOTICE : publishes
    SCHOOL ||--o{ EVENT : schedules
    STUDENT ||--o{ DOCUMENT : owns
    SCHOOL ||--o{ AUDIT_EVENT : records
    USER ||--o{ GUARDIAN_LINK : holds
    STUDENT ||--o{ GUARDIAN_LINK : permits
    ACADEMIC_SESSION ||--o{ SYLLABUS : groups
    SUBJECT ||--o{ SYLLABUS : describes
```

Key schema constraints:

- School-owned records carry a non-null `school_id`; foreign keys for school-scoped relationships should enforce matching school identifiers, including results and enrolments.
- Memberships are unique per user and school. Roles and permissions are associated with the membership, not a globally trusted client value.
- Enrolments preserve academic history across sessions. Result records reference a valid enrolment, examination and subject within the same school; the exam and enrolment must also belong to the same academic session.
- A result is unique for an enrolment, examination and subject unless the assessment model explicitly supports multiple attempts.
- Result publication is separate from mark entry. Students can retrieve only their own permitted, published results.
- School notices and events use explicit publication and visibility states. Platform-wide content should have an independently defined scope.
- Documents store metadata and private storage references, not public links to sensitive files. Public forms can use a separate publishing workflow; admission attachments need an explicit application ownership relationship rather than an existing student ID.
- A guardian link requires identity verification, school approval or another defined verification process, and revocation. It must not grant access to every student in the same school.
- Syllabus records should reference the correct school, subject and academic session. The database must enforce same-school relationships.
- Platform-wide audit events may use a separate platform audit scope; school audit events retain the school identifier.

### Admission lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Submitted
    Submitted --> UnderReview
    UnderReview --> NeedsInformation
    NeedsInformation --> Submitted
    UnderReview --> Approved
    UnderReview --> Rejected
    Approved --> Enrolled
    Rejected --> [*]
    Enrolled --> [*]
```

Approval and enrolment are distinct operations. Enrolment creation must be transactional and idempotent so a repeated request cannot produce duplicate records. Withdrawal, deadlines and appeal rules remain to be defined by participating schools.

### Result publication workflow

```mermaid
sequenceDiagram
    actor Staff
    participant API as Application API
    participant Access as Access control
    participant Results as Academic module
    participant DB as Database
    actor Student

    Staff->>API: Submit result publication request
    API->>Access: Check school and publication permission
    Access-->>API: Authorised
    API->>Results: Validate exam and result records
    Results->>DB: Commit publication and audit event
    DB-->>Results: Transaction committed
    Results-->>API: Publication confirmed
    API-->>Staff: Success response
    Student->>API: Request own published results
    API->>Access: Verify identity and record ownership
    Access-->>API: Authorised
    API->>Results: Retrieve permitted published records
    Results->>DB: Query scoped results
    DB-->>Results: Published records
    Results-->>API: Result view
    API-->>Student: Return published results
```

The workflow illustrates the successful path. Invalid marks, failed permission checks and unsuccessful transactions must return errors without publishing incomplete records.

## API design

Illustrative endpoints for the proposed `/api/v1` interface. They are not available in the documented static frontend.

| Method | Endpoint | Intended access |
| --- | --- | --- |
| GET | `/api/v1/schools` | Public published directory |
| GET | `/api/v1/schools/{schoolId}` | Public published profile |
| GET | `/api/v1/schools/{schoolId}/notices` | Published notices, filtered by visibility |
| GET | `/api/v1/schools/{schoolId}/events` | Published events, filtered by visibility |
| POST | `/api/v1/schools/{schoolId}/admissions` | Authorised applicant workflow |
| GET | `/api/v1/me/admissions` | Applicant's own applications |
| GET | `/api/v1/me/results` | Student's own published results |
| GET | `/api/v1/me/academic-history` | Student's permitted session-wise records |
| GET | `/api/v1/schools/{schoolId}/examinations` | Published or otherwise authorised schedules |
| GET | `/api/v1/schools/{schoolId}/syllabus` | Published or otherwise authorised curriculum |
| PATCH | `/api/v1/schools/{schoolId}/admissions/{admissionId}` | Authorised reviewer; allowed state transitions |
| POST | `/api/v1/schools/{schoolId}/notices` | Staff with notice creation permission |
| POST | `/api/v1/schools/{schoolId}/notices/{noticeId}/publish` | Staff with notice publication permission |
| GET | `/api/v1/documents/{documentId}/download` | Verified resource ownership and document access |
| POST | `/api/v1/schools/{schoolId}/examinations/{examId}/publish` | Staff with result publication permission |

The API should use consistent validation errors, pagination for collections, appropriate HTTP status codes and server-side authorisation. Authentication, rate limits and input validation apply according to each endpoint's exposure and purpose.

## Repository structure

The root layout visible on the repository's `main` branch, including this documentation file:

```text
united-schools-of-kashmir/
├── admin/          # Academic and administrative page content
├── images/         # Image and branding assets
├── pages/          # Additional page directory
├── student/        # Student-facing page directory
├── index.html      # Public homepage
├── styles.css      # Homepage styles
└── README.md       # Project documentation
```

The current homepage references these relative paths: `admin/admission.html`, `admin/examination.html`, `admin/results.html` and `admin/students.html`. Their destination pages were not inspected in this revision. Do not treat folder names as evidence of complete dashboards or protected routes.

The original page plan includes public About, Notices, Results, Examinations, Forms, Documents, Contact and Login views; school administration views for Dashboard, Students, Teachers, Staff, Results, Examinations, Notices, Documents and Settings; and student views for Dashboard, Profile, Results, Academic History, Examinations, Notices and Documents. This is a target information architecture, not a verified file inventory.

### Technology stack

| Technology | Current use |
| --- | --- |
| HTML5 | Document structure and navigation |
| CSS3 | Layout and presentation |
| SVG | Interface iconography |
| Git / GitHub | Version control and repository hosting |

Planned stack choices are deliberately separate: JavaScript for client interaction, a backend framework to be selected, a relational database (PostgreSQL recommended), and private object storage for restricted files. No framework, cloud provider, database connection or third-party integration is claimed to be configured.

## Getting started

Clone the repository:

```bash
git clone https://github.com/klyrostack/united-schools-of-kashmir.git
cd united-schools-of-kashmir
```

Open `index.html` directly in a browser, or start a local development server with Python 3:

```bash
python -m http.server 8000
```

Visit <http://localhost:8000>. On Windows, use `py -m http.server 8000` if Python is installed through the Python launcher. The VS Code Live Server extension is another option.

No package installation, database configuration or API credentials are required to preview the documented homepage.

## Security and privacy

The following controls are requirements for a production implementation, not claims about the current frontend:

- Enforce authentication and school-level permissions on the server; hiding a page or button is not access control.
- Scope queries and mutations to the authorised school, and test cross-school and cross-student access explicitly.
- Use secure transport, managed secrets, appropriate session protections, input validation and rate limiting.
- Keep student data and documents private. Issue short-lived authorised download links only when necessary.
- Record sensitive administrative changes, result publication and permission changes without logging passwords or unnecessary personal data.
- Define retention, backup and restoration procedures, and review applicable student-data privacy requirements before onboarding real institutions.

Never commit real student records, passwords, credentials or private documents to this repository.

## Testing and acceptance criteria

The following checks are intended for development and release review. They are not a report of executed automated tests.

| Area | Acceptance criteria |
| --- | --- |
| Navigation and assets | All intended links resolve; images and styles load; unfinished services are clearly identified. |
| Mobile and accessibility | No unintended horizontal overflow; keyboard navigation, visible focus, meaningful image alternatives, semantic controls and readable contrast. |
| Content states | Loading, empty, error and populated states are handled without misleading placeholder data. |
| Identity and permissions | Unauthenticated private requests fail; missing permissions and cross-school or cross-student access are denied. |
| Admissions | Only authorised state transitions succeed; duplicate enrolments are prevented. |
| Results | Draft marks remain private; failed publication is atomic; published results are available only to permitted users. |
| Documents | Private files cannot be downloaded through guessed identifiers or expired links. |
| Recovery | A database and file restore is exercised before live onboarding. |

Use synthetic records in development and automated tests. Test access denial as deliberately as successful requests.

## Deployment and operations

The static prototype can be served from a static host such as GitHub Pages. A live deployment URL has not been confirmed. Static hosting is suitable for public demonstration only; it cannot enforce private academic access by itself.

For the proposed full-stack version, keep the frontend and API behind HTTPS, deploy the modular backend with managed configuration, and use restricted database and object-storage access. Maintain separate development, staging and production environments, version database migrations, and automate test and deployment checks through CI. Monitor error rates, request latency, backup health and failed authorisation attempts without exposing student data in logs.

Start with one application deployment and a relational database. Introduce caching, background jobs or additional services only when measured workload or a specific operational requirement justifies them.

## Development roadmap

| Phase | Deliverables | Completion criteria |
| --- | --- | --- |
| 1 — Static frontend (current) | Complete navigation, school information and academic service layouts | Responsive pages, accessible controls and working navigation |
| 1b — Client interaction (planned) | JavaScript navigation, disclosure controls, form validation and data-driven views | Keyboard-accessible interactions and predictable loading, empty and error states |
| 2 — Platform foundation | Backend API, identity, memberships and school data | Verified authentication and cross-school isolation |
| 3 — Academic services | Admissions, enrolments, examinations and results | End-to-end validated workflows and controlled publication |
| 4 — Content and documents | Notices, events and private file management | Authorised publishing and private document retrieval |
| 5 — Production readiness | Automated tests, deployment, observability and recovery | Passing permission tests, reviewed privacy controls and tested restores |

## Contributing

Open an issue for a reproducible bug or a proposed feature. For changes, fork the repository, create a focused branch and submit a pull request describing the implementation and how it was tested.

Keep interface changes consistent with the existing design, document changes to application contracts and do not introduce credentials or personal student information into commits.

## Scope and project status

The current deliverable is a frontend prototype, not a production school management system. The architecture diagrams, logical schema, endpoints, roles and workflows document the intended evolution. No real school onboarding, hosted API, populated database, working authentication or production security audit has been established by this documentation.

The public repository root and homepage source were reviewed for this revision. Nested directories could not be inspected, so their contents and behaviour are not represented as verified. The README is not a substitute for a running demonstration or implementation tests.

## Maintainer

Mir Mehran — [@klyrostack](https://github.com/klyrostack)

[Source repository](https://github.com/klyrostack/united-schools-of-kashmir)
