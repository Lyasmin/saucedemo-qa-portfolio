# Jira – Test Management Sample

SauceDemo QA · Jira Cloud (Scrum, team-managed) · Project key **SD**

> **Scope.** Jira holds a **sample** of this project: 5 login test cases run in Sprint 1, one bug and two QA tasks. The official sources are the test cases workbook ([03-test-cases](../../03-test-cases/)) and the bug log ([05-bug-reports](../../05-bug-reports/)). Each Jira item points back to its source.

## 1. Project structure

| Item | In this project | Why |
|---|---|---|
| Space | SauceDemo QA, Scrum, team-managed | Scrum gives sprints and a backlog. Team-managed allows custom work types without an administrator. |
| Epic | SD-1 FR-01 Login · SD-7 FR-02 Product list · SD-8 FR-03 Cart · SD-9 FR-04 Checkout · SD-10 FR-05 Logout and access control | One epic per functional requirement of the SRS, so coverage can be read by requirement. |
| Test Case (custom type) | SD-2 to SD-6 | Separates test cases from tasks. Jira Free has no native test type. |
| Task | SD-11 Exploratory session · SD-12 Cypress automation | QA work that is not a test case. |
| Bug | SD-13 | Defect found during the test run (BUG-001 in the bug log). |
| Sprint | Sprint 1 – Login test execution, with a written sprint goal | The time box in which the sample test cases are run. |

![Backlog with Sprint 1 and the backlog items](jira-02-backlog.png)

## 2. Traceability

| Link | How it is shown in Jira |
|---|---|
| Requirement → test case | Label with the acceptance criterion ID (for example `FR-01-AC2`) and the parent epic |
| Test case → source | "Source" line in the description, pointing to the workbook |
| Test case → result | Comment `Result: Passed · <date> · <browser version>` |
| Bug → requirement | Labels `NFR-01` and `FR-05-AC2` |

Example JQL: which test cases cover acceptance criterion FR-01-AC2?

```
project = SD AND type = "Test Case" AND labels = FR-01-AC2
```

## 3. Test execution in Sprint 1

| Key | Test case | Result |
|---|---|---|
| SD-2 | TC-01-01 Log in with a valid user (smoke) | Passed |
| SD-3 | TC-01-02 Log in with an unknown username | Passed |
| SD-4 | TC-01-03 Log in with a wrong password | Passed |
| SD-5 | TC-01-06 Log in with a locked user | Passed |
| SD-6 | TC-01-07 Log in with both fields empty | Passed |

Workflow: To Do → In Progress → Done. The result, date and browser version are written as a comment before the card is moved to Done.

![Sprint board](jira-01-board.png)

![Test case SD-2 with labels, parent epic and result comment](jira-04-test-case.png)

## 4. Bug and QA tasks

- **SD-13 (BUG-001):** access error message is cut in its error box at 100% zoom. Severity Minor, priority Medium. Later occurrences were added as comments instead of new bugs, because they are the same defect.
- **SD-11 Exploratory session** (session-based test management): ideas collected during the run were added as comments, and the session result is recorded in the last comment.
- **SD-12 Cypress automation:** planned for test cycle 2.

## 5. Space summary

![Space summary: status overview, recent activity and work types](jira-03-summary.png)

> The screenshots were taken on 2026-11-27, during the sprint. Some cards still show the status they had at that moment.

## References

- ISTQB. *Certified Tester Foundation Level Syllabus v4.0.1*, 2024: 1.4.4 traceability, 5.5 defect management.
- Schwaber, K.; Sutherland, J. *The Scrum Guide*, 2020.
- Atlassian. Jira Cloud documentation: JQL, Scrum boards.
