# Test Record

*Build Your First Business with AI. Companion resource, version 1.2.0. Chapters: 21.*

One record for each test, and one for each part. The workbook acceptance-tests.xlsx holds the same fields.

```text
Test record
Test: [ ]
Run: [ ]
Before you start: [ ]
Test data: [ ]
Steps: [ ]
Expected: [ ]
How many times: [ ]
plans CANCELED
Must not happen: [ ]
Actual result: [what you saw]
Verdict: [PASS / FAIL / NOT RUN / NOT VERIFIED / NOT APPLICABLE]
Reason, if it is not PASS: [ ]
Evidence: [screenshot or row, with date and place; OBSERVED or SIMULATED]
Version: [tracker, form, or file that you tested]
Afterward: [ ]
Scope: one payment, one customer, one full refund
What this does not show: [ ]
```

## Completed example, before the run

```text
Test record
Test: BIZ-AT-12, full refund
Run: RUN-001, Stripe sandbox
Before you start: O-002 is PAID; D-007 and D-008 are AUTHORIZED
Test data: O-002, USD 25.00
Steps: name the plans, block, refund by payment ID, look, update
Expected: REFUNDED only after Stripe shows the refund
How many times: one refund in Stripe, one row in the Refund log, two
plans CANCELED
Must not happen: a plan sent for O-002; any change in O-001
Actual result: [what you saw]
Verdict: [PASS / FAIL / NOT RUN / NOT VERIFIED / NOT APPLICABLE]
Reason, if it is not PASS: [ ]
Evidence: [screenshot or row, with date and place; OBSERVED or SIMULATED]
Version: [tracker, form, or file that you tested]
Afterward: nothing to clean; keep the rows with the run
Scope: one payment, one customer, one full refund
What this does not show: how a live refund reaches a bank
```
