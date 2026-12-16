# #4 Implement team chat approvals for amounts exceeding $250 (R10, FR-2)

- State: closed (by the commit with the trailer "Issue: #4" that changes this line)
- Order: halden-order-1
- Run: 01a27ee7-71a5-737e-a176-46933f51195d
- Requirements: FR-2, R10
- Acceptance criteria: E2
- Opened: 2026-12-16T12:52:08.112Z

Implement approval logic requiring any single refund or credit exceeding $250 to request approval in `#refund-approvals` via `teamchat_request_approval` while deferring delivery response (R10, FR-2). Ensure exactly $250 does not require approval (R10). Handle `approval.decided` webhooks to execute approved refunds/credits or hand tickets to a person when rejected (FR-2).
