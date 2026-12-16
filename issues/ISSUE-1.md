# #1 Setup core server, webhook handlers, delivery idempotency, and test suite

- State: closed (by the commit with the trailer "Issue: #1" that changes this line)
- Order: halden-order-1
- Run: 01a27ee7-71a5-737e-a176-46933f51195d
- Requirements: FR-1, FR-5, FR-6, NFR-1, SEC-1, WF-1
- Acceptance criteria: none
- Opened: 2026-12-16T12:52:08.112Z

Set up the web server structure, handle incoming deliveries (`ticket.created` and `approval.decided`), implement idempotency tracking to satisfy FR-5, configure HTTP 503 retry handling for helpdesk outages (FR-6), enforce NFR-1 response time limits, treat ticket text strictly as untrusted data (SEC-1), and establish the initial test harness.
