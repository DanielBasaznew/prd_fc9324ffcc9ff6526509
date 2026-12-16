# #3 Implement late returns, defects, gifts, incomplete returns, kits, and payment actions (R2, R3, R7, R8, R12, FR-7)

- State: closed (by the commit with the trailer "Issue: #3" that changes this line)
- Order: halden-order-1
- Run: 01a27ee7-71a5-737e-a176-46933f51195d
- Requirements: FR-7, R2, R3, R7, R8, R12
- Acceptance criteria: E3, E4, E7, E8, E9
- Opened: 2026-12-16T12:52:08.112Z

Implement late return rules offering store credit or exchanges for days 31-60 and denying them after day 60 (R2). Implement defect coverage for 1 year with replacement-first logic and fallback refunds (R3). Implement incomplete return 15% deductions (R7), gift store-credit-only restrictions (R8), and proportional kit part pricing calculations (R12). Support original payment method refunds, store credit, replacements, and out-of-stock full refunds via payments tools (FR-7).
