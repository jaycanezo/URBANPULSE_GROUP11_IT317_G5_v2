# Product Backlog — UrbanPulse

**Master Workbook:** [URBANPULSE_PRODUCTBACKLOG.xlsx](./URBANPULSE_PRODUCTBACKLOG.xlsx)

The UrbanPulse Product Backlog follows an **Epic → Feature → User Story → Task** hierarchy containing **5 Epics**, **16 Features**, and **48 Approved User Stories** (each with 10+ Given/When/Then acceptance criteria across `Happy`, `Validation`, `Edge`, and `Permission/Error` cases).

---

## Backlog Summary & Epic Roadmap (Each Epic ≥ 1 Month)

| Epic Issue | Features | Sub-issues | Planned Window (35 days) | Stories |
|---|---|---|---|---:|
| [#1 Epic 1: User Management](https://github.com/jaycanezo/URBANPULSE_GROUP11_IT317_G5_v2/issues/1) | F1.1 Login, F1.2 Logout, F1.3 Register, F1.4 Change Password, F1.5 Update Profile, F1.6 Deactivate Account | `#6` – `#23` (`S1.1.1` – `S1.6.3`) | `2026-12-08` → `2027-01-11` | 18 |
| [#2 Epic 2: Civic Reporting](https://github.com/jaycanezo/URBANPULSE_GROUP11_IT317_G5_v2/issues/2) | F2.1 Geo-Tagged Reporting, F2.2 Hazard Categorization | `#24` – `#29` (`S2.1.1` – `S2.2.3`) | `2027-01-05` → `2027-02-08` | 6 |
| [#3 Epic 3: Spatial Visualization](https://github.com/jaycanezo/URBANPULSE_GROUP11_IT317_G5_v2/issues/3) | F3.1 Upvoting Mechanism, F3.2 Map Feed & Analytics, F3.3 Filter & Search | `#30` – `#38` (`S3.1.1` – `S3.3.3`) | `2027-01-19` → `2027-02-22` | 9 |
| [#4 Epic 4: Admin Management](https://github.com/jaycanezo/URBANPULSE_GROUP11_IT317_G5_v2/issues/4) | F4.1 Admin Response Panel, F4.2 Ticket Analysis | `#39` – `#44` (`S4.1.1` – `S4.2.3`) | `2027-02-02` → `2027-03-08` | 6 |
| [#5 Epic 5: Feedback Management](https://github.com/jaycanezo/URBANPULSE_GROUP11_IT317_G5_v2/issues/5) | F5.1 Resolution Rating, F5.2 Citizen Feedback, F5.3 Admin Review & Insights | `#45` – `#53` (`S5.1.1` – `S5.3.3`) | `2027-02-16` → `2027-03-22` | 9 |
| **Total** | **16 Features** | **48 Sub-issues (138 pts)** | **Dec 2026 – Mar 2027** | **48** |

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
