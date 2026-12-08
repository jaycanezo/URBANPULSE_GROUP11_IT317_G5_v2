# Definition of Done (DoD) — UrbanPulse

**Course:** IT317 – Project Management | **Section:** G9 | **Group:** 11  
**Source Document:** [UrbanPulse_Definition_of_Done.docx](./UrbanPulse_Definition_of_Done.docx)

| Role | Name |
|---|---|
| **Product Owner** | Jay R. Cañezo |
| **Business Analyst** | Rhouge Mike S. Cavan |
| **Scrum Master** | Kaina B. Padilla |

---

## Purpose

This Definition of Done (DoD) is the team's shared agreement on when work on **UrbanPulse** can be called complete. An item is marked `Done` in the Product Backlog and Project board only when every applicable criterion below is met. We use two sets: a **Planning DoD** for planning deliverables, and a **Development DoD** for actual software work. The Scrum Master checks the DoD before an item is closed, and the team revisits it during retrospectives.

---

## A. Planning DoD

A planning task or deliverable (requirements, Product Backlog, user stories, WBS and Gantt chart, risk log) is **Done** when all of the following are satisfied:

| # | Area | Done when |
|---:|---|---|
| 1 | **Requirements documented** | The requirements for all five Epics (User Management, Civic Reporting, Spatial Visualization, Admin Management, Feedback Management) are written down in clear, non-conflicting language. Missing or unclear functionalities from the original WBS and Gantt chart have been identified and resolved. |
| 2 | **Product Backlog organized** | The backlog follows the `Epic → Feature → Task` hierarchy. Every Feature has tasks, item numbers are unique, and there are no duplicate or out-of-scope entries. The Business Analyst and Product Owner have reviewed it. |
| 3 | **User stories and criteria defined** | Each Feature has at least **3 user stories** in the User Story List, each with a unique Story ID linked to its Feature ID. Every story passes the **INVEST** check and is marked `Approved` by the Product Owner; a story marked `Rework` is corrected and reviewed again, and none is left as `Rework`. Every story has at least **10 Given/When/Then criteria**, tagged by type (`Happy`, `Validation`, `Edge`, `Permission/Error`), and the criteria count and check columns of the User Story List show the target is met. |
| 4 | **Priorities and dependencies set** | The Product Owner has assigned a business value and priority (`High`, `Medium`, `Low`) to every Epic and Feature, with a short reason for each. Dependencies between items are recorded (for example, *Register* before *Login*, *Geo-Tagged Reporting* before *Map Feed*, and a ticket must be *Resolved* before *Resolution Rating*), and the backlog order reflects them. |
| 5 | **Risks and schedule** | Project risks are listed with likelihood, impact, a mitigation plan, and an owner. Tasks have effort estimates, and the Gantt chart or timeline matches the current backlog. |
| 6 | **Planning documentation complete** | The Team and Project Information sheet, Product Backlog, and related documents are filled in, consistent with each other, free of spelling errors, and saved in the shared team folder with proper file names. |
| 7 | **Team review and agreement** | All members have reviewed the deliverable, comments are resolved, the Product Owner approves it, and the agreement is recorded in the team chat or meeting notes. |
| 8 | **Ready to submit** | The output follows the required template or format and is submitted before the deadline. |

---

## B. Development DoD

A developed task, feature, or user story is **Done** when all of the following are satisfied:

| # | Area | Done when |
|---:|---|---|
| 1 | **Implementation complete** | All tasks under the story are finished and the feature works as described in the user story. No placeholder, hard-coded test data, or leftover debug code remains. |
| 2 | **Code review** | At least one other team member has reviewed the code (for example, through a pull request), all comments are addressed, and the code follows the team's naming and formatting conventions. |
| 3 | **Testing passed** | Unit tests cover the main logic and functional tests cover the full workflow. Edge cases pass, such as invalid input, empty fields, and duplicate actions (double upvote, double rating, repeated registration). |
| 4 | **Acceptance criteria satisfied** | The feature runs in a test environment and is shown during the Sprint Review. The Product Owner has checked it against every acceptance criterion and accepted it. |
| 5 | **Bugs resolved** | There are no open critical or high-severity bugs. Any minor bugs left are logged in the backlog with the Product Owner's agreement, and every fix has been retested. |
| 6 | **Security and quality** | User input is validated and sanitized, passwords are encrypted, admin features are protected by access control, and no credentials or keys are stored in the repository. The interface is usable on common screen sizes and loads without noticeable delay. |
| 7 | **Integration** | The feature is merged into the shared branch, builds without errors, and works with the components it depends on (for example, authentication with protected pages, or the mapping API with report submission). Existing features still work after the merge. |
| 8 | **Documentation and backlog updated** | Setup instructions, API endpoints, database schema changes, and user-facing notes are updated. The task is marked `Done` in the Product Backlog only after all the criteria above are checked off. |

---

## How the Team Uses the DoD

- The Scrum Master reviews the relevant checklist with the team before closing any backlog item.
- If any criterion is not met, the item stays `In Progress` and does **not** count toward the sprint.
- The team may improve the DoD during sprint retrospectives, with the agreement of all members.

---

## Team Agreement

By signing below, each member confirms that they have read the Definition of Done above and agree to follow it throughout the project.

| Name | Role | Status | Date |
|---|---|---|---|
| Jay R. Cañezo | Product Owner | Agreed | 11/30/2026 |
| Rhouge Mike S. Cavan | Business Analyst | Agreed | 11/30/2026 |
| Kaina B. Padilla | Scrum Master | Agreed | 11/30/2026 |
