# FirstBiz Business Specification

*Build Your First Business with AI. Companion resource, version 1.2.0. Chapters: 1-21.*

FirstBiz is an invented business. Its plans do not manage allergies, medical diets or any health condition. Templates are illustrative and are not legal, tax or medical advice.

## The business

- For: busy working parents who cook family dinners during the week
- Problem: the time and effort of deciding what to cook every weekday
- Product: one digital plan with five weekday dinners and one consolidated shopping list, sent as a PDF attached to an email
- Where: United States, prices in USD
- Prices are fictional teaching assumptions, not market prices
- Not included: medical diets, allergy management, therapeutic nutrition advice, health-related personalization, grocery purchasing, physical food delivery

## Offers

| Offer | Plans | Price (USD) | Per plan |
|---|---|---|---|
| two-week pilot (`PILOT-2W`) | 2 | 25 | 12.50 |
| four-plan month (`MONTH-4W`) | 4 | 50 | 12.50 |

A month means four consecutive weekly plans, not a calendar month. Renewal: never automatic; every block of four plans is a new purchase the customer chooses.

## Delivery

Every Sunday by 5:00 p.m. Eastern Time. A plan sent after the deadline is late; the customer may keep it or ask for that plan's usd 12.50 back. Profile changes close on Wednesday at 8:00 p.m. Eastern Time.

## Refunds (illustrative)

- Before the first plan: full refund on request
- After a plan: USD 12.50 back for each plan not yet sent
- Late plan: USD 12.50 back for that plan on request; the record still says the plan was sent
- Stopping: any plan that has not been sent when the message arrives is stopped and refunded at USD 12.50; before Thursday at 8:00 p.m. Eastern Time the stop is confirmed before work on the next plan begins

| When the customer writes | What happens |
|---|---|
| Before the first plan | full refund |
| Before the Thursday cutoff | every plan not yet sent is stopped before work begins and refunded |
| After the cutoff and before the plan is sent | the same refund; the plan is not sent even if it is finished |
| After a plan was sent | that plan is not refunded; every plan not yet sent is |
| Late plan | the customer keeps it or gets USD 12.50 back for it; the row still says SENT and LATE |
| Request outside the offer | nothing more is sent and every plan not yet sent is refunded |

## Payment states

Stripe decides the payment state. The tracker copies it. An order is identified by `stripe_payment_id`, never by email, name, amount or time.

| Payment state | Can become | New delivery allowed? |
|---|---|---|
| `PENDING` | PAID, FAILED | no |
| `FAILED` | nothing (final) | no |
| `PAID` | REFUND_PENDING, REFUND_FAILED, REFUNDED, PARTIALLY_REFUNDED | yes |
| `REFUND_PENDING` | REFUNDED, PARTIALLY_REFUNDED, REFUND_FAILED, PAID | only plans whose financial_status is AUTHORIZED |
| `PARTIALLY_REFUNDED` | REFUND_PENDING, REFUND_FAILED, REFUNDED | only plans whose financial_status is AUTHORIZED |
| `REFUNDED` | REFUND_FAILED | no |
| `REFUND_FAILED` | REFUND_PENDING, REFUNDED, PARTIALLY_REFUNDED, PAID | only plans whose financial_status is AUTHORIZED |

## Plan states

Each plan an order has paid for has its own row, and its own money state.

| Plan state | Can become | May you send it? |
|---|---|---|
| `AUTHORIZED` | REFUND_PENDING, BLOCKED | yes |
| `BLOCKED` | AUTHORIZED, REFUND_PENDING | no |
| `REFUND_PENDING` | REFUNDED, REFUND_FAILED, BLOCKED | no |
| `REFUNDED` | REFUND_FAILED | no |
| `REFUND_FAILED` | REFUND_PENDING, AUTHORIZED | no |

- Amount_refunded counts only refunds that Stripe shows as succeeded.
- A plan can be refunded once.
- The refunds of an order never add up to more than was paid.
- A plan that was sent keeps delivery_status SENT when it is refunded later.
- The other plans and orders do not change.

The two states of an order follow from its plans and the Refund log. The first line that is true wins.

| Field | Value | When |
|---|---|---|
| `payment_status` | `PENDING or FAILED` | the original payment never succeeded; no other line applies |
| `payment_status` | `REFUNDED` | amount_refunded equals amount_paid |
| `payment_status` | `REFUND_PENDING` | a plan is REFUND_PENDING |
| `payment_status` | `REFUND_FAILED` | a plan is REFUND_FAILED |
| `payment_status` | `PARTIALLY_REFUNDED` | amount_refunded is above zero |
| `payment_status` | `PAID` | none of the above |
| `fulfillment_status` | `FULFILLED` | no plan is open and at least one was SENT |
| `fulfillment_status` | `CANCELED` | no plan is open and none was SENT |
| `fulfillment_status` | `BLOCKED` | plans are open and order_hold is YES or none of them is AUTHORIZED |
| `fulfillment_status` | `IN_PROGRESS` | a plan was sent or work on one has begun |
| `fulfillment_status` | `NOT_STARTED` | none of the above |

Hold a whole order with `order_hold`. A written confirmation, recorded in hold_note with its date and place releases it; no calculation changes it.

## What is still open

| Money | Delivery | Is a plan still owed? | Is money still open? |
|---|---|---|---|
| `AUTHORIZED` | `PENDING` | yes | no |
| `AUTHORIZED` | `FAILED` | yes | no |
| `BLOCKED` | `PENDING` | undecided | undecided |
| `REFUND_PENDING` | `PENDING` | no | yes |
| `REFUND_FAILED` | `PENDING` | no | yes |
| `AUTHORIZED` | `SENT` | no | no |
| `REFUNDED` | `CANCELED` | no | no |
| `REFUNDED` | `SENT` | no | no |

## Before you begin a plan

1. Stripe shows Succeeded.
2. Amount, currency, offer and customer are right.
3. The payment ID appears on one order only.
4. The order's order_hold is NO.
5. This plan's financial_status is AUTHORIZED.
6. The customer's out_of_scope is NO.
7. The plan was neither sent nor canceled.

## Before you send a plan

1. All six preparation conditions hold again today.
2. Approval_status is APPROVED for this version of the file, with a name and a date.
3. For a real customer, practical_check is PASS for this version.
4. The address, the order and the file belong together.
5. The plan has not been sent.
6. No cancellation has arrived.

## From a request to a person

- Google Forms response to Work queue: `request_id`
- Work queue to Lead: `lead_id`
- Lead to Customer: `lead_id`
- Customer to Order: `customer_id`
- Order to Delivery: `order_id`
- Delivery to Feedback: `delivery_id`

If the ID is empty, unknown or returns nothing, the task is ON HOLD: no lead, no order and no message. Never match by time, name, email alone, amount or row.

## When a permission changes

| Change | What you do |
|---|---|
| YES to NO | contact_permission NO; nothing is written to them |
| NO to YES | YES for that request only |
| Marketing YES to NO | marketing_permission NO; the request may still be answered |
| Earlier stop and a new request with YES | opted_out stays YES; only that request is answered |
| Shared email address | ON HOLD; ask only if the new answer gives permission to write |
| Changed email address | a new lead until the person says that both are theirs |

A removal is applied to every lead with that email address, even when the name differs. A new permission counts only after the person is identified.

## Experiments

| Experiment | Success | Failure | Inconclusive |
|---|---|---|---|
| EXP-01: Problem discovery | 4 or more of 10 | 1 or fewer of 10 | 2 or 3 of 10 |
| EXP-02: Commercial interest | 3 or more of 20 | fewer than 2 of 20 | exactly 2 of 20 |
| EXP-03: Operational feasibility | 5 customers or more, 2 hours or less, and 90 percent or more on time | fewer than 3 customers, or 3 hours or more, or less than 75 percent on time | anything between |
| EXP-04: Operational feasibility with one base plan | 5 customers or more, 1.5 hours or less, and 90 percent or more on time | fewer than 3 customers, or 2.5 hours or more, or less than 75 percent on time | anything between |

## When a request mentions an allergy or a medical diet

1. Stop the affected plan.
2. Do not send the text to AI.
3. Tell the customer FirstBiz cannot help with allergies or medical diets.
4. Offer the refund.
5. Delete the health detail.
6. Record only that the request was out of scope.
