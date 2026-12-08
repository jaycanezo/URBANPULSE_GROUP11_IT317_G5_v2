# Definition of Ready (DoR) — UrbanPulse

**Course:** IT317 – Project Management | **Section:** G9 | **Group:** 11  
**Source Document:** [UrbanPulse_Definition_of_Ready.docx](./UrbanPulse_Definition_of_Ready.docx)

| Role | Name |
|---|---|
| **Product Owner** | Jay R. Cañezo |
| **Business Analyst** | Rhouge Mike S. Cavan |
| **Scrum Master** | Kaina B. Padilla |

---

## Purpose

This Definition of Ready (DoR) is the team's shared agreement on when a task or user story is ready to move to the next stage of work on **UrbanPulse**. An item is taken into planning or development only when every applicable criterion below is met. We use two sets: a **Planning DoR** for our planning stage, and a **Development DoR** for the software implementation work that follows. The Scrum Master checks the DoR with the team before an item is pulled in.

---

## A. Planning DoR

Applies while the project is in the planning stage and no development has started. A task, feature, or user story is ready for planning when all of the following are true:

| # | Area | Ready when |
|---:|---|---|
| 1 | **Clear requirement** | The item has a title and a plain-language description of what the user needs. The Business Analyst can explain it without ambiguity, and it does not conflict with other backlog items. |
| 2 | **User story written** | The story is recorded under its Epic and Feature in the User Story List in the form `"As a [citizen / admin], I want [goal] so that [benefit]"`, with a unique Story ID linked to its Feature ID. It passes the **INVEST** check (Independent, Negotiable, Valuable, Estimable, Small, Testable), so it is small enough to be planned in one sprint, or it has been split. |
| 3 | **Acceptance criteria drafted** | The story has at least **10 acceptance criteria** in `Given/When/Then` format, each tagged `Happy`, `Validation`, `Edge`, or `Permission/Error`. Together they cover normal use, invalid input, edge cases, and permissions or errors, and each one can be answered with pass or fail. Every number, limit, or area the criteria use (such as file size, time limits, or the covered map area) is defined, and the criteria do not contradict each other or refer to pages that no story builds. |
| 4 | **Priority and value set** | The Product Owner has given the item a business value and priority (`High`, `Medium`, `Low`) with a short reason. |
| 5 | **Dependencies, constraints, and information** | Related items and the order they must be done in are identified (for example, *Register* before *Login*). Constraints such as deadlines, scope, team availability, and free or open-source tools are noted. The references needed to understand the item are on hand, and open questions are logged in the Ambiguity Log with an owner. |
| 6 | **Initial task list and timing** | The Tasks needed for the Feature are listed and given a rough duration in the Gantt chart or timeline. |
| 7 | **Reviewed and agreed** | The Business Analyst and Product Owner have reviewed the item, the whole team understands it, and the Product Owner's decision (`Approved` or `Rework`) is recorded with its date in the User Story List. An item marked `Rework` is not ready until it is fixed and approved again. |

---

## B. Development DoR

Applies once the team begins implementation. A task or user story is ready to be accepted by the development team (moved into `Ready` for a Sprint) when all of the following are true:

| # | Area | Ready when |
|---:|---|---|
| 1 | **Approved requirements** | The Product Owner has marked the user story `Approved` in the User Story List. Its scope is clear and will not change during the sprint. |
| 2 | **Complete acceptance criteria** | The `Given/When/Then` criteria (at least 10 per story) are final, testable, and agreed by the Product Owner and developers. They cover normal use as well as validation, error, edge, and permission cases, and every value they use (limits, times, map boundary) is confirmed by the Product Owner. |
| 3 | **UI/UX reference available** | A wireframe, mockup, or reference exists for every screen the story touches (for example, login, map feed, admin panel), and the data fields to show or collect are known. |
| 4 | **Technical requirements identified** | The team knows the technology, APIs (such as the open-source mapping API), database tables and fields, and security needs (password encryption, role-based access) that the story requires. |
| 5 | **Dependencies, resources, and risks** | Prerequisite items are done or available. The repository, development environment, accounts, tools, and test data needed are accessible to the assigned developer. Known risks are flagged with a mitigation plan. |
| 6 | **Tasks estimated and testable** | The story is split into tasks small enough to finish within the sprint. The team has estimated the effort together and knows how the story will be tested, including the scenarios and test data needed. |
| 7 | **Team understanding and capacity** | Questions are answered, the whole team understands the story, an owner is assigned, and it fits within the sprint capacity. |

---

## How the Team Uses the DoR

- The Scrum Master goes through the relevant checklist with the team before an item enters planning or development.
- If any criterion is not met, the item is **not** pulled into the sprint until it is fixed.
- The team may improve the DoR during sprint retrospectives, with the agreement of all members.

---

## Team Agreement

By signing below, each member confirms that they have read the Definition of Ready above and agree to follow it throughout the project.

| Name | Role | Status | Date |
|---|---|---|---|
| Jay R. Cañezo | Product Owner | Agreed | 11/30/2026 |
| Rhouge Mike S. Cavan | Business Analyst | Agreed | 11/30/2026 |
| Kaina B. Padilla | Scrum Master | Agreed | 11/30/2026 |
