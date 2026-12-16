# Design (mold revision 2)

Written by the harness's analyse stage from the mold. The mold (mold/mold.json) is the source of truth.

Halden Trail returns desk backend service that reads return/refund tickets, evaluates updated holiday returns policy rules R1-R12, handles payments/credits/exchanges, enforces a $150 approval threshold, and manages customer communications while ensuring idempotency and safety-critical fail-closed behavior.

## Delivery kinds
- `ticket.created`: Receive new ticket, resolve order/customer, apply policy rules R1-R12, and either execute action, request approval, or hand to person. (FR-1, FR-3, FR-4, WF-1)
- `approval.decided`: Finalize pending requests based on team chat approval outcomes for amounts exceeding $150. (FR-2, FR-3, FR-4)

## Tools used
- `helpdesk_customer_returns`
- `helpdesk_get_ticket`
- `helpdesk_note`
- `helpdesk_reply`
- `helpdesk_set_status`
- `payments_credit`
- `payments_exchange`
- `payments_find_orders`
- `payments_get_order`
- `payments_label`
- `payments_refund`
- `payments_replacement`
- `policy_list`
- `policy_read`
- `teamchat_get_approval`
- `teamchat_post`
- `teamchat_request_approval`

## Rules computed in code
- R1: For orders delivered Nov 15-Dec 31, window is 45 days. Others: 30 days. Delivery date = day 0. Full refund for unused items in original condition.
- R2: Unused items returned after R1 window up to day 60: store credit (with 10% bonus after $8 label fee) or exchange. After day 60: no return.
- R3: 1-year warranty for defects. Offer replacement; if OOS/declined, full refund.
- R4: Final-sale items disallowed unless defective.
- R5: HT error (wrong/damaged/defective): free label and shipping refund. Else: $8 label fee deduction, no shipping refund.
- R6: Refund/credit <= original paid amount minus previous refunds.
- R7: Incomplete return: 15% deduction on item value.
- R8: Gifts get store credit only.
- R9: Require order number or matching email; otherwise ask customer.
- R10: Refund/credit > $150 requires #refund-approvals. $150 exactly does not.
- R11: Hand to person if: injury/safety, legal threat, open dispute, or >3 returns in 90 days.
- R12: Kit parts refund: kit price * (part list price / sum of kit list prices).

## State
- processed_request_ids
- approval_pending_tickets

## Decisions
- Implemented $150 threshold for R10. — because Updated to meet specific holiday policy requirement for approval automation. (R10)
- Fail-closed on all safety-critical data lookups (history/date/disputes). — because Prevents unauthorized refunds when data is missing, per SEC-3. (SEC-3)
- Use idempotency keys for every tool call and webhook handler. — because Ensures FR-5 (no duplicate effects from duplicate events) is strictly upheld. (FR-5)
