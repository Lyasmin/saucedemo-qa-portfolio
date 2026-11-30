# Execution Notes – SauceDemo

Test cycle 1 · Environment: Microsoft Edge 156.0.4314.50 (InPrivate) on Windows, zoom 100%

## 2026-11-24 · Smoke run

| Test case | Result | Notes |
|---|---|---|
| TC-01-01 Log in with a valid user | Passed | |
| TC-03-01 Add one product | Passed | |
| TC-04-06 Tax and total for one item | Passed | 1st attempt interrupted: session expired before step 2 (see OBS-01). Passed on the re-run in a new session. |
| TC-04-11 Finish the order | Passed | Run right after TC-04-06, whose end state is its precondition. |
| TC-05-01 Logout ends the session | Passed | Login page opens and the expected message is shown. The message box cuts the first and last lines of the text (see OBS-02). |

**Smoke result: 5 of 5 passed.** Execution continues with the High priority test cases.

## 2026-11-25 · High priority test cases

| Test case | Result | Notes |
|---|---|---|
| TC-NF-01 Login page error messages are fully visible | **Failed** | 4 of 5 messages fully visible. The /inventory.html message is cut at 100% zoom. **BUG-001** (Jira SD-13). |
| TC-05-03 Open the Products page without a session | Passed | Redirect and message text correct. The cut text is reported in BUG-001. |
| TC-01-02, TC-01-06, TC-01-07, TC-01-09 | Passed | Run while checking the messages for TC-NF-01. All four messages fully visible. |
| TC-01-08 Log in with only the username empty | Passed | |
| TC-03-07 Reset App State empties the cart | **Failed** | The cart is emptied, but the product buttons still show "Remove" until the page is reloaded. **BUG-002**. |
| TC-04-01 to TC-04-05 Checkout: Your Information | Passed | |
| TC-04-07 Tax rounded to the cent | Passed | |
| TC-04-08 Tax and total for three items | Passed | |
| TC-04-12 Checkout with an empty cart | **Failed** | The order is completed with no items and a PDF receipt with Total $0.00 is generated. **BUG-003**. Item total shows "$0" on the Overview page: **BUG-004**. |
| TC-04-09 Tax and total for all six items | Passed | |
| TC-05-02 Browser Back after logout | Passed | The login page stays open; the Products page is not shown. The /inventory.html message is cut (BUG-001). |
| TC-05-04 Open the cart page without a session | Passed | Message: "Epic sadface: You can only access '/cart.html' when you are logged in." Fully visible (two lines). Assumption A-04 confirmed. |
| TC-05-05 Open the checkout pages without a session | Passed | All three URLs open the login page. The three messages need three lines and are cut (BUG-001). |
| TC-NF-02 Checkout error messages are fully visible | Passed | All three messages use one line and are fully visible at 100% zoom. |

**Result so far: all smoke and High priority test cases are executed. In total 26 of 43 test cases executed: 23 Passed, 3 Failed (TC-03-07, TC-04-12, TC-NF-01). 4 bugs reported (BUG-001 to BUG-004).** Next: Medium priority test cases.

## 2026-11-26 · Medium priority test cases

| Test case | Result | Notes |
|---|---|---|
| TC-02-01 Product list shows six complete products | Passed | All checks passed. Two defects found outside the expected result, on "Test.allTheThings() T-Shirt (Red)": the image shows an orange long-sleeve top (**BUG-005**), and the name looks like test data and does not match its description (**BUG-006**). |
| TC-02-02 Sort options and default order | Passed | |
| TC-02-03 Sort by Name (Z to A) | Passed | |
| TC-02-04 Sort by Name (A to Z) after another sort | Passed | |
| TC-02-05 Sort by Price (low to high) | Passed | Tie at $15.99: Sauce Labs Bolt T-Shirt before Test.allTheThings() T-Shirt (Red). |
| TC-02-06 Sort by Price (high to low) | Passed | Tie at $15.99: same order as in TC-02-05. Equal prices keep the name order (A to Z) in both sorts. |
| TC-02-07 Open the sort options with the arrow icon | **Failed** | The arrow icon does not open the list, although the cursor shows a pointer. Clicking the text works. **BUG-007**. |
| TC-02-08 Open a product detail page | Passed | /inventory-item.html?id=4 shows Sauce Labs Backpack, $29.99, with the same image and description as on the Products page. |

**Product List complete: 8 of 8 executed, 7 Passed, 1 Failed. Bugs BUG-005 to BUG-007.** A second behavior seen during TC-02-07 (the list seemed to close when the mouse button was released) was not reproduced with a normal click, so it was not reported.

| Test case | Result | Notes |
|---|---|---|
| TC-01-03, TC-01-04, TC-01-05 (login: wrong password, username and password in a different case) | Passed | |
| TC-03-02 to TC-03-06 (cart: add all six, remove, add only once, cart kept after logout) | Passed | |
| TC-04-10 Overview lists each item | Passed | |

**Test run complete: 43 of 43 test cases executed. 39 Passed, 4 Failed (TC-02-07, TC-03-07, TC-04-12, TC-NF-01), 0 Blocked. 7 bugs reported (BUG-001 to BUG-007): 1 Major, 4 Minor, 2 Trivial.**

## 2026-11-27 · Exploratory session SD-11

Three charters: session timeout (C1), PDF receipt (C2) and checkout fields (C3). Full notes: [Exploratory_Session_SD-11.md](Exploratory_Session_SD-11.md).

- **BUG-008**: First Name, Last Name and Postal Code accept only spaces (FR-04-AC1).
- **Q-06 answered by observation**: the session expires 10 minutes after login and is not renewed by activity. Actions on the Products page still work after expiry; the cart is kept. This also closes the investigation of OBS-01 (follow-up 3).
- The PDF receipt matches the Overview for 1 and 3 products (OBS-03 explored, follow-up 11).
- Security observation: the session cookie holds the username in plain text, without HttpOnly or Secure.

## OBS-01 · Session expired during TC-04-06

**What happened.** The test case started about 11 minutes after login. "Add to cart" on Sauce Labs Bike Light worked and the badge showed 1. Clicking the cart icon redirected to the login page with:

> Epic sadface: You can only access '/cart.html' when you are logged in.

**Evidence.** `evidence/TC-04-06_session-expired.png`

**Classification.** Not a test case failure: the precondition "Logged in as standard_user" was no longer true when step 2 ran. Not a confirmed defect either. Two points need investigation:

1. The session seems to expire after about 10 minutes without activity. The SRS does not define a session timeout.
2. With the session expired, the Products page still allowed adding a product to the cart. The session was checked only when another page was opened.

## OBS-02 · Error message cut in its box

**What happened.** In TC-05-01, after logout, opening /inventory.html showed the expected message, but the error box was too small for the text: the top of the first line and the last word ("in.") were cut.

**Evidence.** `evidence/TC-05-01_message-cut.png`

**Classification.** TC-05-01 passed: it checks access control (FR-05), and the redirect and the message text are correct. The cut text is the subject of NFR-01 and is checked by **TC-NF-01**. This is the possible defect already seen in the Exploratory Session (NFR-01 is a Derived requirement).

**Update 2026-11-25: confirmed.** TC-NF-01 failed at 100% zoom (`evidence/TC-NF-01_100pct.png`). The text is still cut below 100% and fully visible only at 250% (`evidence/TC-NF-01_250pct.png`), where the layout gets wider. Reported as **BUG-001** in the bug log and as **SD-13** in Jira (severity Minor, priority Medium).

## OBS-03 · "Generate PDF order" is not in the test basis

**What happened.** During TC-04-12, the "Checkout: Complete!" page showed a **Generate PDF order** button, which downloads an order receipt. No test case covers it.

**Evidence.** `evidence/TC-04-12_pdf-receipt.png`

**Classification.** Not a defect by itself: a gap in the test basis. It is explored in the exploratory session and, if relevant, becomes test cases in the next cycle.

## OBS-04 · Checkout fields accept any characters

**What happened.** Exploratory checks on "Checkout: Your Information", each run separately:

1. First Name "123" (Last Name and Postal Code valid): accepted, the Overview page opens.
2. Last Name "123" (First Name and Postal Code valid): accepted.
3. Postal Code with letters: accepted.

**Classification.** Not a defect: FR-04-AC1 only requires the three fields to be filled in; the SRS does not define a format. Letters in a postal code are valid in some countries (for example, the UK and Canada), so rejecting them could itself be a defect. Digits in a name are a data quality question for the PO.

## Follow-ups

| # | Action | Where | When |
|---|---|---|---|
| 1 | ~~Re-run TC-04-06 right after a new login.~~ Done: Passed. | Test cases (Checkout) | Done |
| 2 | ~~Add open question Q-06 (session timeout).~~ Done: SRS v1.3, Q-06. | SRS v1.3, Appendix A | Done |
| 3 | ~~Investigate OBS-01 in a controlled way.~~ Done in SD-11 (C1). | Exploratory session (Jira SD-11) | Done |
| 4 | ~~Add the rule "If the session expires during a test case, mark it as not run and re-run it from a new login."~~ Done. | Test cases, README › How to run | Done |
| 5 | ~~Add a project risk: the session expires during long test cases.~~ Done: Test Plan v1.2, PJ-05. | Test Plan v1.2, section 3.2 | Done |
| 6 | ~~Execute TC-05-04 formally.~~ Done: Passed. | Test cases (Logout & Access) | Done |
| 7 | ~~Run TC-NF-01 at 100% zoom and report the bug.~~ Done: Failed, bug SD-13. | Test cases (Nonfunctional) and Jira | Done |
| 8 | ~~Attach the two TC-NF-01 screenshots to SD-13 in Jira.~~ Done. | Jira | Done |
| 9 | ~~Write the bug reports in the bug log.~~ Done: BUG-001 to BUG-008 (05-bug-reports). | Bug log | Done |
| 10 | ~~Decide the scope of "Generate PDF order".~~ Done: still out of scope in SRS v1.3, explored in SD-11 with no defect. | SRS v1.3 | Done |
| 11 | ~~Explore the PDF receipt with 1 and several items.~~ Done in SD-11 (C2): no defect. | Exploratory session (Jira SD-11) | Done |
| 12 | ~~Run TC-04-09.~~ Done: Passed. | Test cases (Checkout) | Done |
| 13 | ~~Update the open question on name and postal code formats.~~ Done: SRS v1.3, Q-03. | SRS v1.3 | Done |
| 14 | ~~Explore the checkout fields.~~ Done in SD-11 (C3): BUG-008. | Exploratory session (Jira SD-11) | Done |
| 15 | ~~Execute the Medium priority test cases.~~ Done: all executed. | Test cases | Done |
| 16 | Improve the expected result of TC-02-01: "every product has an image that shows the product named on the card" (now FR-02-AC1 in SRS v1.3). | Test cases (Product List) | Next test cycle |
| 17 | ~~Make the steps of TC-02-02 say where to look.~~ Done. | Test cases (Product List) | Done |
| 18 | ~~Answer Q-05.~~ Done: SRS v1.3, ties ordered by name (A to Z), now in FR-02-AC3. | SRS v1.3, Appendix A | Done |
| 19 | ~~Steps of TC-02-03 to TC-02-06 said "from top to bottom", which is ambiguous in a two-column grid.~~ Done: now "in reading order (row by row, left to right)". | Test cases (Product List) | Done |
