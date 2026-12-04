# United Schools of Kashmir (USK)

United Schools of Kashmir is a web portal for bringing school information and academic services across Kashmir into a single place. It is designed for students, parents, teachers and school administrators, with separate sections for public information, academic services and administrative workflows.

The project is currently in frontend development. The public interface is built with HTML and CSS, with backend integration planned for a later stage.

## Features

| Module | Purpose |
| --- | --- |
| Home | Central entry point for school information and academic services. |
| Admissions | Access to admission-related information and future application workflows. |
| Examinations | Dedicated entry point for examination services. |
| Results | Dedicated entry point for academic results. |
| Student portal | Access point for student-related services and academic records. |
| Notices | Sections for notifications, general notices, admissions and student registration. |
| Events | Space for upcoming school events and announcements. |
| School directory | Planned access to participating school information. |

The homepage contains service links, an events section, notice categories and quick-access items. Some items are placeholders; their presence in the interface does not mean the underlying service is operational.

## Architecture

### Current frontend

USK uses a multi-page, browser-rendered frontend. The root page serves as the entry point, while dedicated directories separate administrative, student and general page content. CSS and image assets support the presentation layer.

```mermaid
flowchart TD
    U[Students, parents, teachers and administrators] --> H[index.html]
    H --> N[Public navigation and information]
    H --> Q[Academic service shortcuts]
    H --> E[Events and notices]
    Q --> A[admin/admission.html]
    Q --> X[admin/examination.html]
    Q --> R[admin/results.html]
    Q --> S[admin/students.html]
    C[styles.css] --> H
    I[images/] --> H
```

The service paths shown above are the link targets defined in the homepage. The `admin/` and `student/` directories provide structural separation, not authentication or access control.

### Proposed application architecture

The next stage is to connect the existing interface to a backend API and persistent storage. A modular backend is sufficient for the initial release; separate microservices are not required.

```mermaid
flowchart TD
    P[Public portal] --> API[Backend API]
    S[Student portal] --> API
    A[School administration] --> API
    API --> AUTH[Authentication and authorization]
    AUTH --> M[Application modules]
    M --> SCH[Schools and admissions]
    M --> EX[Examinations and results]
    M --> ST[Student records]
    M --> NT[Notices and events]
    M --> DOC[Document management]
    SCH --> DB[(Relational database)]
    EX --> DB
    ST --> DB
    NT --> DB
    DOC --> DB
    DOC --> FS[(Private document storage)]
```

| Layer | Responsibility |
| --- | --- |
| Presentation | Render public pages, forms and dashboards. |
| API | Validate requests and expose application operations. |
| Authorization | Enforce user permissions and school-level access. |
| Application modules | Handle admissions, examinations, results, student records and notices. |
| Persistence | Store structured records and document metadata. |

This diagram describes the proposed architecture, not a deployed backend. The server framework and database engine have not been specified here.

### Proposed data model

```mermaid
erDiagram
    SCHOOL ||--o{ STUDENT : enrolls
    SCHOOL ||--o{ USER : assigns
    SCHOOL ||--o{ ADMISSION : receives
    SCHOOL ||--o{ EXAMINATION : conducts
    SCHOOL ||--o{ NOTICE : publishes
    SCHOOL ||--o{ EVENT : schedules
    STUDENT ||--o{ RESULT : receives
    EXAMINATION ||--o{ RESULT : produces
    STUDENT ||--o{ DOCUMENT : owns
```

Records should be associated with the relevant school. Results should link to both a student and an examination; uploaded documents should be stored privately with access-controlled metadata. This is a conceptual data model for future implementation.

## Repository structure

```text
united-schools-of-kashmir/
├── admin/        # Administrative and academic service pages
├── images/       # Branding and image assets
├── pages/        # Additional page directory
├── student/      # Student-facing page directory
├── index.html    # Public homepage
├── styles.css    # Homepage stylesheet
└── README.md
```

## Technology stack

- HTML5 — page structure and service navigation.
- CSS3 — layout and visual styling.
- SVG — icons embedded in the homepage.
- Git and GitHub — version control and source hosting.

The homepage does not require a frontend framework, package installation or build step.

## Getting started

Clone the repository:

```bash
git clone https://github.com/klyrostack/united-schools-of-kashmir.git
cd united-schools-of-kashmir
```

Open `index.html` in a browser, or serve the project directory locally using Python 3:

```bash
python -m http.server 8000
```

Visit [http://localhost:8000](http://localhost:8000). Alternatively, open the project in VS Code and use the Live Server extension.

## Development roadmap

- [ ] Complete public navigation and academic service interfaces.
- [ ] Add student and administrator authentication with role-based access.
- [ ] Implement school registration and school-scoped record management.
- [ ] Connect admissions, examinations and results to persistent storage.
- [ ] Add dynamic notices, events and document management.
- [ ] Test accessibility, mobile layouts, validation and access restrictions before deployment.

Real student records must not be committed to the repository or exposed through static pages. Administrative actions and access to academic records must be authorized on the server before production use.

## Contributing

Open an issue to report a bug or propose a change. For code contributions, fork the repository, create a branch and submit a pull request describing the changes and how they were tested. Keep related changes together and avoid committing credentials or personal student information.

## Maintainer

Mir Mehran — [@klyrostack](https://github.com/klyrostack)
