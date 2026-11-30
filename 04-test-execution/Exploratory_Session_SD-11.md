# Exploratory Session – SD-11

Tester: Larissa Yasmin · Date: 2026-11-27 · Environment: https://www.saucedemo.com, Microsoft Edge 156.0.4314.50 (InPrivate), Windows, zoom 100%

Approach: session-based test management (ISTQB CTFL v4.0.1, 4.4.2). Each charter has a goal and a time box. Notes were written during the session, not afterwards.

## Charters

| # | Charter | Time box | Source |
|---|---|---|---|
| C1 | Explore the **session timeout** with standard_user, a stopwatch and the browser DevTools to discover after how long the session expires and which actions check it. | 25 min | OBS-01, Q-06 |
| C2 | Explore the **"Generate PDF order" receipt** with 1 and 3 products to discover whether the receipt matches the Overview page. | 20 min | OBS-03 |
| C3 | Explore the **checkout fields** with unusual inputs to discover whether a required field can be bypassed or the input is shown incorrectly. | 25 min | OBS-04 |

## Notes

### C1 · Session timeout

| # | Time after login | Action | Result |
|---|---|---|---|
| 1 | 0 min | DevTools → Application → Cookies | One cookie, `session-username`. Its value is the username in plain text. It expires 10 minutes after login. HttpOnly and Secure are not set. |
| 2 | After expiry | Add to cart on Sauce Labs Backpack | Works: the button changes to "Remove" and the badge shows 1, although the session has expired. |
| 3 | After expiry | Click the cart icon | Redirect to the login page with "Epic sadface: You can only access '/cart.html' when you are logged in." |
| 4 | After a new login, same window | Look at the cart | Sauce Labs Backpack is still in the cart (badge 1). |
| 5 | New login, 2 minutes, Add to cart, open the cart | Read the cookie Expires before and after (refresh) | Expires does not change. The session ends 10 minutes after login, even while the user is active. |

### C2 · PDF receipt

| Cart | Overview (Item total / Tax / Total) | PDF receipt | Match? |
|---|---|---|---|
| Sauce Labs Bike Light | $9.99 / $0.80 / $10.79 | Same item and amounts | Yes |
| Backpack, Bolt T-Shirt, Onesie | $53.97 / $4.32 / $58.29 | Same items and amounts | Yes |

Name, postal code and date are correct. The PDF file name uses UTC time (`..._15-47-18.pdf`), while the receipt shows local time (5:47 PM). The PDF has no quantity column (the Overview shows QTY 1).

### C3 · Checkout fields

| Field | Input | Result |
|---|---|---|
| First Name | 3 spaces | Accepted: Continue opens the Overview |
| Last Name | 3 spaces | Accepted |
| Postal Code | 3 spaces | Accepted |
| First Name | `<b>User</b>` | Accepted (shown as text in the field) |
| First Name | `O'Brien` | Accepted |
| First Name | `User 😀` | Accepted |
| First Name | About 300 characters | Accepted |

## Findings

| ID | Finding | Type | Evidence |
|---|---|---|---|
| F-1 | The session expires 10 minutes after login and is not renewed by activity (absolute timeout only). Actions on the Products page still work after expiry; the user is sent to the login page only when opening another page. The cart is kept. | Question for the PO (Q-06), with a recommendation: an idle timeout renewed by activity and a longer absolute timeout (OWASP Session Management Cheat Sheet) | SD-11_C1_cookie.png, SD-11_C1_cart-after-expiry.png |
| F-2 | The session cookie holds the username in plain text and has no HttpOnly or Secure flag. | Security observation (OWASP ASVS, session management). Observed only; the cookie was not changed. | SD-11_C1_cookie.png |
| F-3 | The PDF receipt matches the Overview for 1 and 3 products. | Observation: no defect | SD-11_C2_*.png |
| F-4 | PDF file name in UTC, receipt in local time; no quantity column in the PDF. | Observation | SD-11_C2_pdf-1-item.png |
| F-5 | First Name, Last Name and Postal Code accept only spaces. | **Bug BUG-008** (FR-04-AC1) | Screenshot to be added |
| F-6 | Digits, HTML tag, apostrophe, emoji and long text are accepted in First Name. | Question (Q-03 already open) | SD-11_C3_*.png |

## Session summary

- Time used: about 70 minutes in total.
- Bugs: 1 (BUG-008) · Questions for the PO: 1 new (Q-06), 1 updated (Q-03) · Observations: 3
- Areas not covered and ideas for a next session: how the HTML tag, emoji and long text are shown in the PDF receipt; the Overview and PDF with fields that contain only spaces (evidence for BUG-008).
