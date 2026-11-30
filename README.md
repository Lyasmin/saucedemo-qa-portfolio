# SauceDemo – QA Portfolio Project

Manual testing project of the [SauceDemo](https://www.saucedemo.com) web store, done from requirements to test completion, following the test process of the **ISTQB Certified Tester Foundation Level (CTFL v4.0.1)** syllabus and the documents of **ISO/IEC/IEEE 29119-3**.

SauceDemo has no public specification, so the requirements were first reconstructed from an exploratory session. Every test case is traced to a requirement, and every failure is traced to a bug report.

## Results at a glance

| Item | Result |
|---|---|
| Test cases executed | **43 of 43** (39 passed, 4 failed) |
| Requirement coverage | **25 of 25** requirements with an executed test case |
| Exploratory sessions | 2 (session-based, with charters) |
| Bugs reported | **8** (2 Major, 4 Minor, 2 Trivial) |
| Recommendation | **Not ready for release**: 2 Major defects in checkout allow orders that cannot be delivered |

## Test process

| ISTQB activity | What was done | Document |
|---|---|---|
| Test analysis | Requirements reconstructed from an exploratory session, with acceptance criteria, source (Observed, Derived, Assumption) and priority | [SRS v1.3](01-requirements/SauceDemo_SRS.pdf) |
| Test planning | Scope, risk register (impact × likelihood), approach, techniques, entry and exit criteria | [Test Plan v1.2](02-test-plan/SauceDemo_Test_Plan.pdf) |
| Test design | 43 test cases with equivalence partitioning, boundary value analysis, decision tables and state transition; traceability matrix and dashboard | [Test Cases](03-test-cases/SauceDemo_Test_Cases.xlsx) |
| Test execution | Smoke first, then by risk level; results, evidence and observations | [Execution Notes](04-test-execution/Execution_Notes.md) · [Evidence](04-test-execution/evidence) |
| Exploratory testing | Session SD-11: session timeout, PDF receipt and checkout fields | [Exploratory Session SD-11](04-test-execution/Exploratory_Session_SD-11.md) |
| Defect management | Bug log with severity, priority, steps, evidence and status | [Bug Log](05-bug-reports/SauceDemo_Bug_Reports.xlsx) |
| Test completion | Exit criteria, metrics, residual risks, recommendation and lessons learned | [Test Completion Report](06-test-summary/SauceDemo_Test_Completion_Report.pdf) |

## Tools

Microsoft Edge and its developer tools · Excel / LibreOffice Calc · Jira ([sample](04-test-execution/jira/README.md) of test cases and one bug in a Scrum sprint) · Markdown · Git and GitHub

## Repository structure

```
01-requirements     Software Requirements Specification
02-test-plan        Test Plan
03-test-cases       Test cases, execution results, traceability matrix
04-test-execution   Execution notes, exploratory session, evidence, Jira sample
05-bug-reports      Bug log
06-test-summary     Test Completion Report
```

## Next steps

- Test cycle 2: automation of 7 test cases (smoke, one per feature, one known bug) with **Cypress**, run in **GitHub Actions** (Test Plan v1.2, section 4.7).

## Author

Larissa Yasmin · [LinkedIn](https://www.linkedin.com/in/larissa-yasmin) · [GitHub](https://github.com/Lyasmin)
