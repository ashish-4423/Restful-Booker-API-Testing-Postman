# Restful-Booker API Testing — Postman

![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Newman](https://img.shields.io/badge/Newman-CLI-green?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-Test_Scripts-yellow?style=for-the-badge&logo=javascript&logoColor=black)
![Status](https://img.shields.io/badge/Tests-20%20Passed%20%7C%200%20Failed-brightgreen?style=for-the-badge)

API test suite for the [Restful-Booker API](https://restful-booker.herokuapp.com) covering 10 endpoints, 20 assertions, and full request chaining — executable in Postman or via Newman CLI. Built to demonstrate real-world functional API testing practice including multi-environment configuration, token-based auth, and documented API behaviour anomalies.
> API Documentation: [Restful-Booker API Docs](https://restful-booker.herokuapp.com/apidoc/index.html)

---

## What This Project Covers

| Area | Details |
|---|---|
| **Authentication** | Token generation via POST /auth, stored as environment variable |
| **Request Chaining** | Token and Booking ID auto-propagated across requests — no manual copy-paste |
| **CRUD Operations** | GET, POST, PUT, PATCH, DELETE — all endpoints covered with assertions |
| **Negative Testing** | Invalid token, missing required fields, non-existent booking ID |
| **Assertions** | Status code, response body fields, data integrity checks on every request |
| **Multi-Environment** | LOCAL, SIT, UAT — same collection runs across all three without modification |
| **Newman CLI** | Collection executed via CLI with HTMLExtra report generated |

---

## Project Structure

```
Restful-Booker API Tests (Collection)
│
├── 01 - Auth
│   └── Generate Token                  # POST /auth — extracts and stores token
│
├── 02 - Bookings
│   ├── Get All Bookings                # GET /booking
│   ├── Create Booking                  # POST /booking — extracts and stores bookingId
│   ├── Get Booking By ID               # GET /booking/{{bookingId}}
│   ├── Update Booking                  # PUT /booking/{{bookingId}} — full update
│   ├── Partial Update Booking          # PATCH /booking/{{bookingId}} — partial update
│   └── Delete Booking                  # DELETE /booking/{{bookingId}}
│
└── 03 - Negative Tests
    ├── Invalid Token                   # PUT with invalid token → expects 403
    ├── Missing Required Field          # POST with incomplete body → expects 500
    └── Invalid Booking ID              # GET /booking/999999 → expects 404
```

---

## Environments

| Environment | Base URL | Purpose |
|---|---|---|
| LOCAL ENV | https://restful-booker.herokuapp.com | Local / dev testing |
| SIT ENV | https://restful-booker.herokuapp.com | System integration testing |
| UAT ENV | https://restful-booker.herokuapp.com | User acceptance testing |

> API Documentation: [Restful-Booker API Docs](https://restful-booker.herokuapp.com/apidoc/index.html)

> **Note:** PROD environment is intentionally excluded. In real projects, testers do not have write access to production — running POST, PUT, PATCH, or DELETE against production is a serious incident risk.

All three environments use the same base URL since Restful-Booker is a single shared demo server. The multi-environment structure demonstrates the correct practice of environment separation — in real projects each environment has a distinct URL.

---

## How to Import and Run in Postman

**Step 1 — Import the collection**
- Open Postman → Click **Import**
- Select `Restful-Booker API Tests.postman_collection.json`

**Step 2 — Import environments**
- Go to **Environments** → Click **Import**
- Import all three: `LOCAL ENV`, `SIT ENV`, `UAT ENV`
- Open each environment and set the `baseUrl` variable value to:
  `https://restful-booker.herokuapp.com`

**Step 3 — Run via Collection Runner**
- Select the active environment (e.g. SIT ENV) from the top-right dropdown
- Click **Run collection**
- Ensure requests run in this order:

| # | Request | Reason |
|---|---|---|
| 1 | Generate Token | Populates `{{token}}` — all authenticated requests depend on this |
| 2 | Get All Bookings | No dependency |
| 3 | Create Booking | Populates `{{bookingId}}` — all subsequent requests depend on this |
| 4 | Get Booking By ID | Depends on `{{bookingId}}` |
| 5 | Update Booking | Depends on `{{bookingId}}` + `{{token}}` |
| 6 | Partial Update Booking | Depends on `{{bookingId}}` + `{{token}}` |
| 7 | Delete Booking | Depends on `{{bookingId}}` + `{{token}}` |
| 8 | Invalid Token | Depends on `{{bookingId}}` |
| 9 | Missing Required Field | No dependency |
| 10 | Invalid Booking ID | No dependency |

---

## How to Run via Newman (CLI)

**Prerequisites**
- Node.js v22 LTS
- Newman: `npm install -g newman`
- HTMLExtra Reporter: `npm install -g newman-reporter-htmlextra`

**Run command**
```bash
newman run "Restful-Booker API Tests.postman_collection.json" \
  -e "Restful-Booker SIT ENV.postman_environment.json" \
  -r htmlextra \
  --reporter-htmlextra-export "report.html"
```

> **Important:** Before running, open the environment JSON file and ensure the `baseUrl` key has its `value` field set to `https://restful-booker.herokuapp.com`. Postman exports only initial values — if the field is empty, all requests will fail with `Invalid URI`.

---

## Test Results Summary

| Metric | Result |
|---|---|
| Total Requests | 10 |
| Total Assertions | 20 |
| Passed | 20 |
| Failed | 0 |
| Total Run Duration | 4.1s |
| Average Response Time | 331ms |



**[View Full HTML Report-click on the link and download raw file for reference](https://github.com/ashish-4423/Restful-Booker-API-Testing-Postman/blob/main/report.html)**

---

## Known API Behaviours

During testing, two behaviours were identified that deviate from standard REST conventions. These are **not test failures** — assertions have been written against the actual observed behaviour. Documented here to demonstrate active analysis during testing, not passive script execution.

| # | Endpoint | Expected (Standard REST) | Actual Observed | Severity | How Handled |
|---|---|---|---|---|---|
| 1 | `POST /booking` — missing required fields | `400 Bad Request` — client error, invalid input | `500 Internal Server Error` — server crashes instead of validating | Medium — missing input validation on server | Assertion written against `500`; documented as API defect |
| 2 | `DELETE /booking/:id` — successful deletion | `204 No Content` — standard delete response | `201 Created` — semantically incorrect, implies resource creation | Low — functional behaviour correct, response code misleading | Assertion written against `201`; documented as non-standard behaviour |

> **Why this matters:** A tester who only checks "did the request succeed" would miss both of these. Correct testing means knowing what the API *should* return and flagging when it doesn't — even when the deviation doesn't cause an immediate failure.

---

## Key Concepts Demonstrated

| Concept | What It Means | Why It Matters |
|---|---|---|
| **Request Chaining** | Token and Booking ID extracted from responses and stored as variables — reused automatically in subsequent requests | Mirrors correlation in JMeter — same concept, different tool |
| **Environment Variables** | No hardcoded URLs, tokens, or IDs anywhere in the collection | Switch environments by changing one dropdown — zero request edits |
| **Negative Testing** | Tests written to verify the API *fails correctly*, not just succeeds | An API returning 200 for invalid input is as broken as one that crashes |
| **Assertion Strategy** | Every request asserts status code + body fields where applicable | PATCH specifically asserts unchanged fields stayed unchanged — not just response code |
| **PROD Exclusion** | No PROD environment in the collection | Standard industry practice — testers never run write operations against production |

---

## Tech Stack

| Tool | Purpose |
|---|---|
| **Postman v12** (Desktop) | Collection building, manual execution, environment management |
| **Newman CLI** | Headless collection runner for CI-style execution |
| **newman-reporter-htmlextra** | HTML test report generation |
| **Node.js v22 LTS** | Newman runtime |
| **JavaScript** | Postman test scripts |
| **Restful-Booker API** | API under test — by [Mark Winteringham](https://restful-booker.herokuapp.com) |

---

## Author

**Ashish Pawar**
📧 ashishpawar04042003@gmail.com
🔗 [LinkedIn](www.linkedin.com/in/ashishpawar4423)