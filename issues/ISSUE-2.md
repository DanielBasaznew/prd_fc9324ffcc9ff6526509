# #2 Implement customer identification, safety checks, and basic returns policy (R1, R4, R5, R6, R9, R11)

- State: closed (by the commit with the trailer "Issue: #2" that changes this line)
- Order: halden-order-1
- Run: 01a27ee7-71a5-737e-a176-46933f51195d
- Requirements: FR-3, FR-4, SEC-3, R1, R4, R5, R6, R9, R11
- Acceptance criteria: E1, E5, E6, E10
- Opened: 2026-12-16T12:52:08.112Z

Implement order lookup and customer identification via order numbers or email matching (R9). Incorporate safety checks including open disputes, injury/safety incidents, legal threats, and 90-day return history counts > 3 via `helpdesk_customer_returns`, failing closed securely if data is missing (SEC-3, R11). Implement standard window refunds (R1), final-sale restrictions (R4), shipping fee handling and label deductions (R5), and refund/credit caps (R6). Ensure decision summaries name policy clauses (FR-4) and replies follow formatting and signing rules (FR-3).
