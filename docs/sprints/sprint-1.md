# Sprint 1 — Core Authentication Foundation

> **Status:** Planned  
> **Sprint Duration:** 2 weeks (`2026-12-08` – `2026-12-21`)  
> **Scrum Master:** Kaina B. Padilla | **Product Owner:** Jay R. Cañezo | **Business Analyst:** Rhouge Mike S. Cavan

---

## Sprint Goal

Establish the foundational citizen and admin authentication workflow (**Register → Email Verification → Login → Logout**) with password encryption, session handling, and role-based routing so all subsequent UrbanPulse reporting and admin features have a secure user foundation.

---

## Sprint Capacity & Estimation Scale

- **Story Point Scale (Fibonacci):** `1` (XS), `2` (S), `3` (M), `5` (L), `8` (XL — split if > 8)
- **Target Sprint Capacity:** ~24–30 Story Points *(adjust during Sprint Planning based on team availability)*
- **Dependency Order Enforced:** `F1.3 Register` → `F1.1 Login` → `F1.2 Logout` (per DoR/DoD)

---

## Sprint 1 Backlog (9 Stories · 24 Story Points)

| Issue | Story ID | Feature | User Story Summary | Priority | Size | Estimate (pts) | Assignee | Status |
|---|---|---|---|---|---|---:|---|---|
| [#12](https://github.com/jaycanezo/URBANPULSE_GROUP11_IT317_G5_v2/issues/12) | `S1.3.1` | F1.3 Register | Register citizen account with name, email, password | P0 (High) | M | 3 | TBD | Ready |
| [#13](https://github.com/jaycanezo/URBANPULSE_GROUP11_IT317_G5_v2/issues/13) | `S1.3.2` | F1.3 Register | Live password rules feedback while typing | P0 (High) | S | 2 | TBD | Ready |
| [#14](https://github.com/jaycanezo/URBANPULSE_GROUP11_IT317_G5_v2/issues/14) | `S1.3.3` | F1.3 Register | Confirm email address via verification link | P0 (High) | M | 3 | TBD | Ready |
| [#6](https://github.com/jaycanezo/URBANPULSE_GROUP11_IT317_G5_v2/issues/6) | `S1.1.1` | F1.1 Login | Citizen login with email and password | P0 (High) | M | 3 | TBD | Ready |
| [#7](https://github.com/jaycanezo/URBANPULSE_GROUP11_IT317_G5_v2/issues/7) | `S1.1.2` | F1.1 Login | Temporary 15-min lockout after 5 wrong passwords | P0 (High) | M | 3 | TBD | Ready |
| [#8](https://github.com/jaycanezo/URBANPULSE_GROUP11_IT317_G5_v2/issues/8) | `S1.1.3` | F1.1 Login | Admin login and role-isolated redirect to admin panel | P0 (High) | M | 3 | TBD | Ready |
| [#9](https://github.com/jaycanezo/URBANPULSE_GROUP11_IT317_G5_v2/issues/9) | `S1.2.1` | F1.2 Logout | Citizen manual logout & session invalidation | P1 (Medium) | S | 2 | TBD | Ready |
| [#10](https://github.com/jaycanezo/URBANPULSE_GROUP11_IT317_G5_v2/issues/10) | `S1.2.2` | F1.2 Logout | Automatic logout after 30 minutes of inactivity | P1 (Medium) | M | 3 | TBD | Ready |
| [#11](https://github.com/jaycanezo/URBANPULSE_GROUP11_IT317_G5_v2/issues/11) | `S1.2.3` | F1.2 Logout | Admin panel logout with unsaved-changes warning | P1 (Medium) | S | 2 | TBD | Ready |

**Total Planned Points:** 24 pts (9 User Stories) — tracked live on [Current Sprint Board](https://github.com/users/jaycanezo/projects/2/views/2)

---

## Pre-Sprint DoR Gate

Before moving stories to `In progress`, verify the [Definition of Ready](../agile/Definition_of_Ready.md):
- [ ] All Sprint 1 stories are `Approved` by the Product Owner with 10+ finalized Given/When/Then ACs.
- [ ] Wireframes/mockups for Register, Login, and Admin landing screens are linked.
- [ ] Auth stack, password hashing algorithm, session/token strategy, and DB user schema are confirmed.
- [ ] Repository access, dev environment, and test accounts are ready for all team members.

---

## Daily Scrum Log

| Date | Yesterday | Today | Blockers |
|---|---|---|---|
| `YYYY-MM-DD` | — | Kickoff & environment setup | None |

---

## Sprint Review Notes

- **Completed Stories:** *(list Story IDs that passed all Development DoD checks)*
- **Carryover Stories:** *(list any unfinished stories returning to Backlog / Sprint 2)*
- **PO Acceptance Feedback:** *(notes from Product Owner review)*

---

## Sprint Retrospective

- **What went well:**
  - 
- **What could be improved:**
  - 
- **Action items for Sprint 2:**
  - 
