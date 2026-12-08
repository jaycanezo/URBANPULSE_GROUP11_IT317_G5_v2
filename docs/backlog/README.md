# Product Backlog — UrbanPulse

**Master Workbook:** [URBANPULSE_PRODUCTBACKLOG.xlsx](./URBANPULSE_PRODUCTBACKLOG.xlsx)

The UrbanPulse Product Backlog follows an **Epic → Feature → User Story → Task** hierarchy containing **5 Epics**, **16 Features**, and **48 Approved User Stories** (each with 10+ Given/When/Then acceptance criteria across `Happy`, `Validation`, `Edge`, and `Permission/Error` cases).

---

## Backlog Summary

| Epic | Features | Story IDs | Stories |
|---|---|---|---:|
| **Epic 1: User Management** | F1.1 Login, F1.2 Logout, F1.3 Register, F1.4 Change Password, F1.5 Update Profile, F1.6 Deactivate Account | `S1.1.1` – `S1.6.3` | 18 |
| **Epic 2: Civic Reporting** | F2.1 Geo-Tagged Reporting, F2.2 Hazard Categorization | `S2.1.1` – `S2.2.3` | 6 |
| **Epic 3: Spatial Visualization** | F3.1 Upvoting Mechanism, F3.2 Map Feed & Analytics, F3.3 Filter & Search | `S3.1.1` – `S3.3.3` | 9 |
| **Epic 4: Admin Management** | F4.1 Admin Response Panel, F4.2 Ticket Analysis | `S4.1.1` – `S4.2.3` | 6 |
| **Epic 5: Feedback Management** | F5.1 Resolution Rating, F5.2 Citizen Feedback, F5.3 Admin Review & Insights | `S5.1.1` – `S5.3.3` | 9 |
| **Total** | **16 Features** | **48 Stories** | **48** |

---

## Key Execution Dependencies

Respect these dependency chains during Sprint Planning:

1. **Authentication Foundation:** `F1.3 Register` → `F1.1 Login` → `F1.2 Logout` → `F1.4 Change Password` / `F1.5 Update Profile` / `F1.6 Deactivate Account`
2. **Core Reporting & Map Pipeline:** `Epic 1 (Auth)` → `F2.1 Geo-Tagged Reporting` & `F2.2 Hazard Categorization` → `F3.2 Map Feed & Analytics` → `F3.1 Upvoting Mechanism` & `F3.3 Filter & Search`
3. **Admin Triage & Moderation:** `F1.1 Login (Admin RBAC)` + `Epic 2 (Reports)` → `F4.1 Admin Response Panel` & `F4.2 Ticket Analysis`
4. **Post-Resolution Feedback Loop:** `F4.1 Admin Response Panel (Status = Resolved)` → `F5.1 Resolution Rating` & `F5.2 Citizen Feedback` → `F5.3 Admin Review & Insights`

---

## How Items Are Tracked in GitHub

- **Epics** are tracked as GitHub Issues labeled `Epic` and displayed on the **Roadmap** view.
- **User Stories** are tracked as GitHub Issues labeled `User-story` (plus their Epic label), linked as **Sub-issues** under their parent Epic, and managed across **Sprint Planning** and the **Current Sprint (Kanban)** board.
- **Technical Tasks** live as markdown checklists inside each User Story issue rather than separate top-level issues.
