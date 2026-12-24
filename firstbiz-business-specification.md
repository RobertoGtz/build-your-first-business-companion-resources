# FirstBiz Business Specification

*Build Your First Business with AI. Companion resource, version 1.0.0. Chapters: 1-21.*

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
- Stopping: email before Thursday at 8:00 p.m. Eastern Time to stop the coming Sunday's plan and every later one

## Payment states

Stripe decides the payment state. The tracker copies it. An order is identified by `stripe_payment_id`, never by email, name, amount or time.

| Payment state | Can become | New delivery allowed? |
|---|---|---|
| `PENDING` | PAID, FAILED | no |
| `FAILED` | nothing (final) | no |
| `PAID` | REFUND_PENDING, REFUNDED, PARTIALLY_REFUNDED | yes |
| `REFUND_PENDING` | REFUNDED, PARTIALLY_REFUNDED, REFUND_FAILED | only plans whose financial_status is AUTHORIZED |
| `PARTIALLY_REFUNDED` | REFUND_PENDING, REFUNDED | only plans whose financial_status is AUTHORIZED |
| `REFUNDED` | nothing (final) | no |
| `REFUND_FAILED` | REFUND_PENDING | only plans whose financial_status is AUTHORIZED |

## Plan states

Each plan an order has paid for has its own row, and its own money state.

| Plan state | Can become | May you send it? |
|---|---|---|
| `AUTHORIZED` | REFUND_PENDING, BLOCKED | yes |
| `BLOCKED` | AUTHORIZED, REFUND_PENDING | no |
| `REFUND_PENDING` | REFUNDED, REFUND_FAILED | no |
| `REFUNDED` | nothing (final) | no |
| `REFUND_FAILED` | REFUND_PENDING, AUTHORIZED | no |

- A plan can be refunded once.
- The refunds of an order never add up to more than was paid.
- A plan that was sent keeps delivery_status SENT when it is refunded later.
- The other plans and orders do not change.

## Before you send a plan

1. Stripe shows Succeeded.
2. Amount, currency, offer and customer are right.
3. The payment ID appears on one order only.
4. The plan's financial_status is AUTHORIZED.
5. The customer's out_of_scope is NO.
6. The plan is APPROVED and not sent yet.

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
