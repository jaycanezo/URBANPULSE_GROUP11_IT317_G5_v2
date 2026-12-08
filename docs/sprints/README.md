# Sprint & Kanban Workflow Guide — UrbanPulse

**Live Project Board:** [URBANPULSE_GROUP11_IT317_G5_v2](https://github.com/users/jaycanezo/projects/2)

UrbanPulse uses a **Scrumban (Sprint + Kanban)** workflow in GitHub Projects so the team gets time-boxed delivery cadences (**Sprints**) alongside continuous visual flow (**Kanban**).

---

## 1. Project Board Views

| View | Layout | Purpose | Filter / Grouping |
|---|---|---|---|
| **Current Sprint** | Board (Kanban) | Daily execution for the active sprint | `sprint:@current -label:Epic` · Columns: `Status` |
| **Kanban Backlog** | Board (Kanban) | Full Kanban overview across all columns | Column by `Status` · Sort by `Priority` |
| **Sprint Planning** | Table | Assign stories to `Sprint 1`, `Sprint 2`, etc. and balance points | Group by `Sprint` · Sum `Estimate` |
| **Roadmap** | Roadmap | High-level Epic timeline across sprints | Filter `label:Epic` · Dates: `Start date` → `Target date` |
| **Team Items** | Table | Workload check across team members | Group by `Status` · Slice by `Assignees` |

---

## 2. Kanban Status Columns & WIP Limits

```text
Backlog  →  Ready  →  In progress  →  In review  →  Done
```

| Column | Entry Rule | Recommended WIP Limit |
|---|---|---|
| **Backlog** | Approved or candidate stories awaiting sprint selection | None |
| **Ready** | Passes the [Definition of Ready](../agile/Definition_of_Ready.md), assigned to a `Sprint`, estimated, and prioritized | Sprint capacity |
| **In progress** | Actively being worked on by an assigned owner | Max **2** items per developer |
| **In review** | Pull Request opened and awaiting peer code review + PO verification | Max **3** items team-wide |
| **Done** | Passes every item in the [Definition of Done](../agile/Definition_of_Done.md) and merged to `main` | None |

---

## 3. Sprint Cadence (1-Week or 2-Week Sprints)

1. **Sprint Planning:** Select highest-priority stories respecting [backlog dependencies](../backlog/README.md#key-execution-dependencies), verify DoR, set `Sprint`, `Priority`, `Size`, `Estimate`, and `Assignees`, and move selected stories to `Ready`.
2. **Daily Check-in:** Update Kanban cards (`Ready → In progress → In review`), flag blockers early, and keep WIP within limits.
3. **Sprint Review:** Demo completed `Done` stories against all 10 Acceptance Criteria for Product Owner sign-off.
4. **Sprint Retrospective:** Record what worked, what didn't, and concrete improvements in the sprint document (e.g., [sprint-1.md](./sprint-1.md)).

---

## Sprint Index

- [Sprint 1 — Core Authentication Foundation (Epic 1)](./sprint-1.md)
