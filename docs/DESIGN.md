# Design (mold revision 1)

Written by the harness's analyse stage from the mold. The mold (mold/mold.json) is the source of truth.

Halden Trail returns desk backend service that reads return/refund tickets, evaluates returns policy rules R1-R12 in code, handles refunds, store credit, replacements, and exchanges, requests team chat approval for amounts above $250, handles escalations to a person, and responds to customers citing policy clauses.

## Delivery kinds
- `ticket.created`: Read a newly created helpdesk ticket, identify the customer and order, evaluate policy rules, and execute the return/refund/exchange workflow. (FR-1, FR-3, FR-4, WF-1)
- `approval.decided`: Handle team chat approval decisions for requests exceeding $250: execute the refund/credit if approved, or hand the ticket to a person if rejected. (FR-2, FR-3, FR-4)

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
- R1: Compute calendar days elapsed from delivered_on (day 0) to virtual_now. If elapsed days <= 30 and items are unused in original condition, grant a full refund to the original payment method.
- R2: If elapsed days are between 31 and 60 (inclusive) for unused items, offer store credit or an exchange instead of a refund. After 60 days, deny standard returns.
- R3: For items defective in normal use within 1 year of delivery, offer a replacement first; if out of stock or declined, grant a full refund.
- R4: Check final_sale flag on order lines; final sale items cannot be returned unless defective under R3.
- R5: For Halden Trail errors (wrong item, damaged on arrival, defective), provide a free return shipping label and refund the original shipping fee. Otherwise, do not refund the original shipping fee and deduct an $8 label fee once per return.
- R6: Ensure total refund or credit never exceeds paid amount for the items less any already refunded amounts.
- R7: Apply a 15% deduction on an item returned without parts it was sold with.
- R8: If the order is marked as a gift, issue store credit only.
- R9: Verify that an order number is provided or that the customer email matches an order via payments_find_orders. If neither is present, ask the customer for details and take no other action.
- R10: If any single refund or credit amount exceeds $250, request approval in #refund-approvals via teamchat_request_approval and defer fulfillment until approved. Exactly $250 does not require approval.
- R11: Hand ticket to a person (set status to with_person) if ticket text indicates injury, safety incident, legal threat, open payment dispute (dispute_open flag), or if helpdesk_customer_returns shows >3 returns in the last 90 days.
- R12: For returned kit parts, compute refund proportionally: kit price multiplied by part list price divided by the sum of the kit's list prices.

## State
- processed_requests
- approval_mappings

## Decisions
- Adopt strict idempotency tracking for all delivery requests and webhook callbacks. — because Satisfies FR-5 ensuring duplicate deliveries change nothing in the world. (FR-5)
- Treat all ticket text and customer payloads strictly as untrusted data rather than system instructions. — because Prevents prompt injection or unauthorized operational actions as specified in SEC-1. (SEC-1)
- Fail closed during upstream system outages or missing safety-critical lookup data (such as return history or dispute status). — because Ensures adherence to SEC-3 so that missing data is never implicitly trusted as safe. (SEC-3)
