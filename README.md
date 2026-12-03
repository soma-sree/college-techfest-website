# 🎉 College TechFest Website

> A centralized platform to plan, promote, manage, and participate in our college's annual technical festival.

![Project](https://img.shields.io/badge/Project-College%20TechFest-blueviolet)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)
![Contributions](https://img.shields.io/badge/Contributions-Welcome-brightgreen)

## 📌 About the Project

**college-techfest-website** is a team project to design and build a website for a college technical festival (TechFest). The platform will share festival information, showcase events, allow students to register, and help organizers manage participants and event details from one place.

The website aims to provide:
- A modern, responsive, and easy-to-use festival website.
- Event listings with descriptions, schedules, rules, and prizes.
- Participant registration and confirmation.
- Organizer tools to manage events and registrations.
- Announcements, FAQs, contact details, and festival updates.

> **Note:** The technology stack and features below are a proposed project plan. Update them to match the team's final decisions and implementation.

---

## 🎯 Project Objectives

- Create an attractive and mobile-friendly TechFest website.
- Publish accurate information about the festival and its events.
- Make event discovery and registration simple for students.
- Store event and registration data in a structured database.
- Provide organizers with a secure way to manage website content.
- Test, deploy, and maintain the website collaboratively.

## 👥 Intended Users

| User | Main Activities |
|---|---|
| Visitors | View festival details, events, schedules, FAQs, and contact information |
| Participants | Browse events, register, and view registration status |
| Organizers / Admins | Create and update events, view registrations, publish announcements, and manage content |

## ✨ Planned Features

### Public Website
- Home page with festival theme, dates, highlights, and call-to-action.
- About TechFest page with objectives and organizing team.
- Events page with categories, search, and event details.
- Event schedule and venue information.
- Sponsors and partners section.
- Gallery for photos and highlights.
- FAQs and contact form.
- Responsive design for mobile, tablet, and desktop.

### Participant Features
- Registration form with participant details.
- Individual or team registration (depending on event rules).
- Registration confirmation and unique registration reference.
- View registration status (optional, based on final scope).

### Organizer Features
- Admin login and role-based access.
- Add, edit, publish, or archive events.
- View, search, and export registrations.
- Update schedules, announcements, FAQs, and key website content.
- Dashboard with registration and event summaries.

---

## 🧰 Proposed Technology Stack

| Layer | Suggested Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript / React |
| Backend | Node.js with Express |
| Database | MySQL |
| Authentication | Session or JWT-based admin authentication |
| UI / Styling | CSS, Bootstrap, or Tailwind CSS |
| Version Control | Git and GitHub |
| Deployment | Vercel / Netlify (frontend) and Render / Railway / college server (backend) |

The team may replace these technologies based on project requirements and available experience.

---

## 🗂️ Proposed Project File Structure

```text
college-techfest-website/
│
├── client/                         # Frontend application
│   ├── public/
│   │   ├── images/                 # Logo, banners, event images
│   │   └── favicon.ico
│   ├── src/
│   │   ├── assets/                 # Images, icons, fonts
│   │   ├── components/              # Navbar, footer, cards, forms
│   │   ├── pages/                   # Home, About, Events, Contact
│   │   ├── layouts/                 # Shared page layouts
│   │   ├── services/                 # API request functions
│   │   ├── styles/                   # Global and page styles
│   │   ├── utils/                    # Helpers and validators
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
│
├── server/                          # Backend application
│   ├── src/
│   │   ├── config/                  # Database and environment config
│   │   ├── controllers/             # Request handling logic
│   │   ├── middleware/              # Auth, validation, error handling
│   │   ├── models/                  # Database models / queries
│   │   ├── routes/                  # API route definitions
│   │   ├── services/                 # Business logic
│   │   ├── validators/               # Input validation rules
│   │   ├── app.js
│   │   └── server.js
│   ├── migrations/                   # Database migration scripts
│   └── package.json
│
├── database/
│   ├── schema.sql                    # Table definitions
│   └── seed.sql                      # Sample development data
│
├── docs/
│   ├── project-plan.md                # Timeline, milestones, task ownership
│   ├── requirements.md                # Functional and non-functional needs
│   ├── wireframes/                    # Page designs and UI sketches
│   └── api-documentation.md            # API endpoints and examples
│
├── tests/                             # Unit, integration, and end-to-end tests
├── .env.example                       # Example environment variables
├── .gitignore
├── CONTRIBUTING.md
└── README.md
```

> This is a suggested structure. For a small project, the team can simplify it; for a larger project, separate admin pages and shared modules as needed.

---

## 🧱 Database Schema

The following is a proposed relational database design using MySQL. It supports public event listings, participant registrations, team registrations, and organizer accounts.

### Entity Relationships

```mermaid
erDiagram
    USERS ||--o{ REGISTRATIONS : submits
    EVENTS ||--o{ REGISTRATIONS : receives
    REGISTRATIONS ||--o{ REGISTRATION_MEMBERS : includes
    USERS ||--o{ ANNOUNCEMENTS : creates

    USERS {
        int user_id PK
        varchar name
        varchar email UK
        varchar password_hash
        enum role
        datetime created_at
    }
    EVENTS {
        int event_id PK
        varchar title
        varchar slug UK
        text description
        varchar category
        datetime event_date
        varchar venue
        decimal fee
        int team_min
        int team_max
        enum status
        datetime created_at
    }
    REGISTRATIONS {
        int registration_id PK
        varchar registration_code UK
        int user_id FK
        int event_id FK
        varchar team_name
        enum status
        datetime registered_at
    }
    REGISTRATION_MEMBERS {
        int member_id PK
        int registration_id FK
        varchar participant_name
        varchar participant_email
        varchar college
    }
    ANNOUNCEMENTS {
        int announcement_id PK
        varchar title
        text message
        int created_by FK
        datetime published_at
        enum status
    }
```

### Table Overview

| Table | Purpose |
|---|---|
| `users` | Stores participant and organizer account details |
| `events` | Stores event descriptions, category, date, venue, fee, and registration limits |
| `registrations` | Connects a participant/team to an event and tracks registration status |
| `registration_members` | Stores the individual members of a team registration |
| `announcements` | Stores festival updates and notices posted by organizers |

### Suggested SQL Schema

```sql
CREATE DATABASE college_techfest;
USE college_techfest;

CREATE TABLE users (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    role ENUM('participant', 'admin') NOT NULL DEFAULT 'participant',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE events (
    event_id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(150) NOT NULL,
    slug VARCHAR(180) NOT NULL UNIQUE,
    description TEXT NOT NULL,
    category VARCHAR(80),
    event_date DATETIME,
    venue VARCHAR(150),
    fee DECIMAL(10,2) NOT NULL DEFAULT 0.00,
    team_min INT NOT NULL DEFAULT 1,
    team_max INT NOT NULL DEFAULT 1,
    status ENUM('draft', 'published', 'closed', 'archived')
        NOT NULL DEFAULT 'draft',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE registrations (
    registration_id INT AUTO_INCREMENT PRIMARY KEY,
    registration_code VARCHAR(30) NOT NULL UNIQUE,
    user_id INT NOT NULL,
    event_id INT NOT NULL,
    team_name VARCHAR(120),
    status ENUM('pending', 'confirmed', 'cancelled')
        NOT NULL DEFAULT 'pending',
    registered_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_registration_user
        FOREIGN KEY (user_id) REFERENCES users(user_id),
    CONSTRAINT fk_registration_event
        FOREIGN KEY (event_id) REFERENCES events(event_id)
);

CREATE TABLE registration_members (
    member_id INT AUTO_INCREMENT PRIMARY KEY,
    registration_id INT NOT NULL,
    participant_name VARCHAR(100) NOT NULL,
    participant_email VARCHAR(150) NOT NULL,
    college VARCHAR(150),
    CONSTRAINT fk_member_registration
        FOREIGN KEY (registration_id)
        REFERENCES registrations(registration_id)
        ON DELETE CASCADE
);

CREATE TABLE announcements (
    announcement_id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(150) NOT NULL,
    message TEXT NOT NULL,
    created_by INT NOT NULL,
    published_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status ENUM('draft', 'published') NOT NULL DEFAULT 'draft',
    CONSTRAINT fk_announcement_admin
        FOREIGN KEY (created_by) REFERENCES users(user_id)
);
```

**Important database notes**
- Never store plain-text passwords. Store only secure password hashes.
- Validate emails, team size, event capacity, and registration deadlines in the backend.
- Consider adding `event_capacity`, `registration_deadline`, payment fields, or a `payments` table only if those features are in scope.
- Add indexes and constraints after finalizing expected search and reporting needs.
- Restrict admin actions with authentication and authorization middleware.

---

## 🧭 Project Plan & Task Checklist

### Phase 1 — Planning and Requirements
- [ ] Agree on festival name, theme, audience, and goals.
- [ ] Identify website users and their needs.
- [ ] Finalize features for the first release (MVP).
- [ ] Collect event details: title, description, rules, prizes, venue, schedule, team size, and fee.
- [ ] Confirm registration process and data to be collected.
- [ ] Assign team roles and owners.
- [ ] Create project timeline, milestones, and task board.
- [ ] Document functional and non-functional requirements.

**Deliverables:** Requirements document, scope, timeline, task assignments.

### Phase 2 — UI/UX Design
- [ ] Create sitemap and navigation flow.
- [ ] Prepare wireframes for Home, About, Events, Event Details, Registration, FAQs, and Contact.
- [ ] Select colors, typography, logo, and visual theme.
- [ ] Design responsive layouts for mobile and desktop.
- [ ] Review designs with the team and festival organizers.

**Deliverables:** Approved wireframes, design system, page mockups.

### Phase 3 — Frontend Development
- [ ] Set up frontend project and reusable components.
- [ ] Build navbar, footer, buttons, cards, and form components.
- [ ] Develop Home and About pages.
- [ ] Build event listing and event details pages.
- [ ] Add event category filters and search (if required).
- [ ] Create registration form and client-side validation.
- [ ] Build FAQ, contact, sponsors, and gallery sections.
- [ ] Ensure responsive behavior and accessible UI.
- [ ] Add loading, empty, and error states.

**Deliverables:** Responsive website interface connected to API or mock data.

### Phase 4 — Backend and Database
- [ ] Set up backend project and environment configuration.
- [ ] Connect backend to MySQL.
- [ ] Create database tables and migrations.
- [ ] Implement event listing and event detail APIs.
- [ ] Implement participant registration API.
- [ ] Generate unique registration codes.
- [ ] Add admin authentication and authorization.
- [ ] Implement event CRUD operations for admins.
- [ ] Implement registration search, status updates, and export.
- [ ] Add input validation, error handling, and logging.
- [ ] Protect against duplicate registrations and invalid team sizes.

**Deliverables:** Working APIs, database, admin access, and validated registration flow.

### Phase 5 — Integration
- [ ] Connect frontend pages to backend APIs.
- [ ] Replace temporary/mock data with real database data.
- [ ] Test registration from form submission to database storage.
- [ ] Display API validation and error messages clearly.
- [ ] Verify event updates appear on the public website.
- [ ] Confirm admin changes cannot be made by public users.

**Deliverables:** End-to-end website workflow.

### Phase 6 — Testing and Quality Assurance
- [ ] Test all navigation links and page routes.
- [ ] Test valid and invalid registration inputs.
- [ ] Test duplicate and closed-event registration cases.
- [ ] Test admin login, permissions, and logout.
- [ ] Test event creation, editing, publishing, and archiving.
- [ ] Test on Chrome, Firefox, and mobile browsers.
- [ ] Check responsiveness, accessibility, and performance.
- [ ] Test API failure and database connection error handling.
- [ ] Fix bugs and conduct a final regression test.

**Deliverables:** Test checklist, bug report, stable release candidate.

### Phase 7 — Deployment and Launch
- [ ] Choose hosting and deployment environment.
- [ ] Configure production environment variables.
- [ ] Deploy frontend, backend, and database.
- [ ] Set up HTTPS and production admin credentials.
- [ ] Add initial event, schedule, sponsor, and FAQ content.
- [ ] Test the live registration flow.
- [ ] Confirm backup and recovery process.
- [ ] Share the website with students and organizers.

**Deliverables:** Live website, launch checklist, and backup plan.

### Phase 8 — Maintenance and Post-Fest
- [ ] Monitor registrations and website errors.
- [ ] Update event schedules and announcements when needed.
- [ ] Respond to participant queries.
- [ ] Export and securely archive registration data.
- [ ] Publish results, winners, and festival highlights.
- [ ] Collect feedback and document improvements for next year.

**Deliverables:** Final festival archive, feedback summary, and maintenance notes.

---

## 🔌 Proposed API Endpoints

Base URL example: `/api`

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| `GET` | `/events` | Public | List published events |
| `GET` | `/events/:id` | Public | Get event details |
| `POST` | `/auth/login` | Public | Admin/participant login, if accounts are implemented |
| `POST` | `/registrations` | Participant | Register for an event |
| `GET` | `/registrations/me` | Participant | View own registrations, if accounts are implemented |
| `GET` | `/admin/events` | Admin | View all events |
| `POST` | `/admin/events` | Admin | Create an event |
| `PUT` | `/admin/events/:id` | Admin | Update an event |
| `DELETE` | `/admin/events/:id` | Admin | Archive or remove an event |
| `GET` | `/admin/registrations` | Admin | Search and view registrations |
| `PATCH` | `/admin/registrations/:id/status` | Admin | Update registration status |
| `POST` | `/admin/announcements` | Admin | Publish an announcement |

Use consistent response formats, validation, authentication, and meaningful HTTP status codes. Avoid permanently deleting registration records unless there is a clear data-retention policy.

---

## 🗓️ Suggested Milestones

| Milestone | Outcome |
|---|---|
| M1: Scope Approved | Requirements, features, and team responsibilities agreed |
| M2: Design Ready | Wireframes and visual theme approved |
| M3: Frontend MVP | Main public pages and registration form completed |
| M4: Backend MVP | Database, event APIs, and registration workflow working |
| M5: Admin Tools | Event and registration management completed |
| M6: Testing Complete | Critical bugs fixed and user flows verified |
| M7: Website Launched | Live website reviewed and ready for festival visitors |

The actual dates should be added to the team's project board or `docs/project-plan.md`.

## 🤝 Team Roles & Collaboration

Suggested responsibilities (one person may take multiple roles):

- **Project Coordinator:** Tracks progress, meetings, deadlines, and scope.
- **UI/UX Designer:** Creates wireframes, theme, and responsive page designs.
- **Frontend Developer(s):** Builds pages, components, forms, and API integration.
- **Backend Developer(s):** Implements APIs, database, authentication, and admin functions.
- **QA / Documentation Lead:** Tests features, tracks bugs, and maintains project documentation.
- **Content / Event Coordinator:** Collects and verifies event details, schedule, FAQs, sponsors, and announcements.

### Git Workflow
1. Create an issue for each task or bug.
2. Create a branch from `main`, for example `feature/event-listing` or `fix/registration-validation`.
3. Commit small, meaningful changes.
4. Open a Pull Request and request a teammate's review.
5. Test changes before merging.
6. Keep `main` stable and deployment-ready.

Suggested commit messages:
- `feat: add event listing page`
- `feat: create participant registration API`
- `fix: validate team size`
- `docs: update database schema`
- `test: cover registration workflow`

---

## 🚀 Getting Started

### Prerequisites
Install the tools required by the selected stack:
- Git
- Node.js and npm
- MySQL
- A code editor such as Visual Studio Code

### Setup (Proposed Node.js + React + MySQL workflow)

```bash
# Clone the repository
git clone https://github.com/<your-org-or-username>/college-techfest-website.git

# Enter the project directory
cd college-techfest-website

# Install frontend dependencies
cd client
npm install

# Install backend dependencies
cd ../server
npm install
```

1. Create a MySQL database using `database/schema.sql`.
2. Copy `.env.example` to `.env` inside the backend directory (or the location agreed by the team).
3. Add your local database credentials and required configuration.
4. Run the backend and frontend using the scripts configured in their respective `package.json` files.
5. Open the local frontend URL shown in the terminal.

> The exact commands may change after the team selects and configures the stack. Never commit `.env` files, passwords, API keys, or production credentials.

## 🔐 Security & Privacy Checklist

- [ ] Hash passwords with a secure password-hashing algorithm.
- [ ] Validate and sanitize all user input on the server.
- [ ] Use parameterized SQL queries or a safe ORM.
- [ ] Apply admin-only authorization to management endpoints.
- [ ] Keep secrets in environment variables.
- [ ] Use HTTPS in production.
- [ ] Collect only participant information that is genuinely needed.
- [ ] Limit access to registration exports and protect backups.
- [ ] Define a data-retention and deletion policy.

## 📚 Documentation

Project documentation should be maintained in the `docs/` folder:

- `project-plan.md` — tasks, owners, deadlines, milestones, and progress.
- `requirements.md` — functional requirements and quality expectations.
- `api-documentation.md` — endpoint details, request/response examples, and error codes.
- `wireframes/` — page layouts and design references.

## 🌱 Future Enhancements

- Email registration confirmations and reminders.
- QR-code check-in and attendance tracking.
- Online payment integration (only if required and securely implemented).
- Event feedback and certificate generation.
- Leaderboard and result announcements.
- Analytics dashboard for organizers.
- Progressive Web App (PWA) support.

## 🙌 Contributing

Contributions from team members are welcome!

1. Check the Issues board for available tasks.
2. Discuss major changes before implementation.
3. Follow the team's branch and commit conventions.
4. Test your changes and update documentation.
5. Submit a Pull Request for review.

## 📄 License

Add a license after the team confirms how the project may be used and shared. For a public student project, an open-source license such as MIT may be considered.

---

<p align="center">
  Made with 💻, teamwork, and 🎉 for our college TechFest
</p>
