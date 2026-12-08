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

## Sprint 1 Backlog (Candidate Stories)

| Story ID | Feature | User Story Summary | Priority | Size | Estimate (pts) | Assignee | Status |
|---|---|---|---|---|---:|---|---|
| `S1.3.1` | F1.3 Register | Register citizen account with name, email, password | High | M | 3 | TBD | Ready |
| `S1.3.2` | F1.3 Register | Live password rules feedback while typing | High | S | 2 | TBD | Ready |
| `S1.3.3` | F1.3 Register | Confirm email address via verification link | High | M | 3 | TBD | Ready |
| `S1.1.1` | F1.1 Login | Citizen login with email and password | High | M | 3 | TBD | Ready |
| `S1.1.2` | F1.1 Login | Temporary 15-min lockout after 5 wrong passwords | High | M | 3 | TBD | Ready |
| `S1.1.3` | F1.1 Login | Admin login and role-isolated redirect to admin panel | High | M | 3 | TBD | Ready |
| `S1.2.1` | F1.2 Logout | Citizen manual logout & session invalidation | Medium | S | 2 | TBD | Ready |
| `S1.2.2` | F1.2 Logout | Automatic logout after 30 minutes of inactivity | Medium | M | 3 | TBD | Ready |
| `S1.2.3` | F1.2 Logout | Admin panel logout with unsaved-changes warning | Medium | S | 2 | TBD | Ready |

**Total Planned Points:** 24 pts (9 User Stories)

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
