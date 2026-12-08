# UrbanPulse — Group 11 (IT317 Project Management)

Agile project management repository, Product Backlog, and **Scrumban (Kanban + Sprint)** workspace for **UrbanPulse** — a civic hazard reporting platform featuring geo-tagged reporting, spatial map visualization, community upvoting, municipal admin triage, and post-resolution citizen feedback.

---

## Team Members

| Role | Name |
|---|---|
| **Product Owner** | Jay R. Cañezo |
| **Business Analyst** | Rhouge Mike S. Cavan |
| **Scrum Master** | Kaina B. Padilla |

---

## Repository Structure

```text
URBANPULSE_GROUP11_IT317_G5_v2/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── config.yml                  # Issue chooser configuration & DoR/DoD links
│   │   ├── epic.md                     # Epic issue template (Roadmap level)
│   │   ├── user-story.md               # User Story template (INVEST + 10+ ACs)
│   │   └── bug-report.md               # Bug report template
│   └── PULL_REQUEST_TEMPLATE.md        # PR checklist aligned with Development DoD
├── docs/
│   ├── agile/
│   │   ├── Definition_of_Ready.md      # Readable Markdown DoR
│   │   ├── Definition_of_Done.md       # Readable Markdown DoD
│   │   ├── UrbanPulse_Definition_of_Ready.docx
│   │   └── UrbanPulse_Definition_of_Done.docx
│   ├── backlog/
│   │   ├── README.md                   # Backlog overview & execution dependencies
│   │   └── URBANPULSE_PRODUCTBACKLOG.xlsx
│   └── sprints/
│       ├── README.md                   # Kanban + Sprint workflow guide & WIP limits
│       └── sprint-1.md                 # Sprint 1 plan, daily log, review & retro
├── .gitignore
└── README.md
```

---

## Product Backlog Overview (5 Epics · 16 Features · 48 Approved User Stories)

| Epic | Features | Stories |
|---|---|---:|
| **Epic 1: User Management** | F1.1 Login, F1.2 Logout, F1.3 Register, F1.4 Change Password, F1.5 Update Profile, F1.6 Deactivate Account | 18 |
| **Epic 2: Civic Reporting** | F2.1 Geo-Tagged Reporting, F2.2 Hazard Categorization | 6 |
| **Epic 3: Spatial Visualization** | F3.1 Upvoting Mechanism, F3.2 Map Feed & Analytics, F3.3 Filter & Search | 9 |
| **Epic 4: Admin Management** | F4.1 Admin Response Panel, F4.2 Ticket Analysis | 6 |
| **Epic 5: Feedback Management** | F5.1 Resolution Rating, F5.2 Citizen Feedback, F5.3 Admin Review & Insights | 9 |

See [docs/backlog/README.md](./docs/backlog/README.md) for dependency chains and [URBANPULSE_PRODUCTBACKLOG.xlsx](./docs/backlog/URBANPULSE_PRODUCTBACKLOG.xlsx) for the full approved User Story List.

---

## Kanban + Sprint (Scrumban) Workflow

- **Live Project Board:** [URBANPULSE_GROUP11_IT317_G5_v2 (Kanban & Sprints)](https://github.com/users/jaycanezo/projects/2)
  - [Current Sprint (Kanban Board)](https://github.com/users/jaycanezo/projects/2/views/2) · [Kanban Backlog](https://github.com/users/jaycanezo/projects/2/views/1) · [Sprint Planning](https://github.com/users/jaycanezo/projects/2/views/5) · [Roadmap](https://github.com/users/jaycanezo/projects/2/views/4) · [Team Items](https://github.com/users/jaycanezo/projects/2/views/3)

We combine **time-boxed Sprints** (`Sprint` Iteration field) with a **5-stage Kanban flow**:

```text
Backlog  →  Ready  →  In progress  →  In review  →  Done
```

- **Roadmap view:** Tracks high-level **Epics** (`label:Epic`) with `Start date` and `Target date`.
- **Sprint Planning view:** Table grouped by `Sprint` to allocate prioritized User Stories (`label:User-story`) and balance story point estimates.
- **Current Sprint (Kanban) view:** Active board filtered by `sprint:@current -label:Epic` so only actionable User Stories move across Kanban columns.
- **Hierarchy:** Every User Story is linked as a **Sub-issue** under its parent Epic; technical tasks stay as checklists inside each User Story.

Read the full workflow guide in [docs/sprints/README.md](./docs/sprints/README.md).

---

## Project Documents & Agreements

- **Agile Governance:**
  - [Definition of Ready (Markdown)](./docs/agile/Definition_of_Ready.md) · [Word (.docx)](./docs/agile/UrbanPulse_Definition_of_Ready.docx)
  - [Definition of Done (Markdown)](./docs/agile/Definition_of_Done.md) · [Word (.docx)](./docs/agile/UrbanPulse_Definition_of_Done.docx)
- **Backlog & Sprints:**
  - [Product Backlog Overview](./docs/backlog/README.md) · [Master Workbook (.xlsx)](./docs/backlog/URBANPULSE_PRODUCTBACKLOG.xlsx)
  - [Sprint & Kanban Workflow Guide](./docs/sprints/README.md) · [Sprint 1 Plan](./docs/sprints/sprint-1.md)
