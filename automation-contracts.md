# Automation Contracts

*Build Your First Business with AI. Companion resource, version 1.2.0. Chapters: 14.*

Nothing here was run by the author in a live account. Your own run is the evidence.

## AUTO-01: New form response email

| Part | Contract |
|---|---|
| Kind | native |
| Trigger | a response is submitted to the pilot form |
| Input | the response |
| Preconditions | notifications switched on by the form owner |
| Steps | Google Forms sends an email to the founder |
| Output | one email |
| Side effect | none for the customer |
| Human approval | not needed; the founder is the only recipient |
| Duplicates | two submissions give two emails; match on the Lead tab |
| Failure | no email arrives |
| Recovery | open the Form responses tab during the daily check |
| Fallback | daily check of the tab |
| Cost | free |
| Evidence | configuration |

## AUTO-02: Automatic payment update

Retired. V1 tested it but never built it; reconciliation stays manual (Chapter 10).

## AUTO-03: Stripe receipt email

| Part | Contract |
|---|---|
| Kind | native |
| Trigger | a live payment succeeds |
| Input | the payment and its email |
| Preconditions | Successful payments switched on in Customer emails |
| Steps | Stripe emails the receipt |
| Output | one receipt |
| Side effect | one email to the customer |
| Human approval | the setting is approved once |
| Duplicates | one receipt per payment |
| Failure | no receipt in the history |
| Recovery | send it from the payment page |
| Fallback | send the receipt by hand |
| Cost | free |
| Evidence | configuration; a manual test receipt is separate; automatic sending cannot run in a sandbox |

## AUTO-04: Gmail vacation responder

| Part | Contract |
|---|---|
| Kind | native |
| Trigger | a message arrives while it is on |
| Input | any message |
| Preconditions | dates and text set |
| Steps | Gmail replies with the fixed text |
| Output | one reply |
| Side effect | one email to the sender |
| Human approval | text approved once |
| Duplicates | Gmail limits repeats |
| Failure | no reply |
| Recovery | answer by hand |
| Fallback | answer by hand |
| Cost | free |
| Evidence | configuration |

## AUTO-05: Profile to work queue

| Part | Contract |
|---|---|
| Kind | connected |
| Platform | Make |
| Trigger | a new answer to the form (Google Forms, Watch Responses) |
| Input | Response ID, creation time and the permission answer |
| Preconditions | the Work queue tab exists, the Google connections are authorized, Process data in order is on |
| Steps | keep answers with permission YES, search Work queue for the request_id, add one row only when Total number of bundles is 0; a search that fails stops the run and adds nothing |
| Output | one Work queue row with task_status TO CHECK |
| Side effect | one new row; nothing is sent to a customer |
| Human approval | payment eligibility and plan approval stay with the founder |
| Duplicates | request_id is searched before a row is added; safe while one scenario runs in order and nobody adds rows at the same time; not a guarantee against two writers |
| Failure | the scenario history shows an error, or a response has no queue row |
| Recovery | turn the scenario off, compare, add the missing row with its request_id, turn it on, run again |
| Fallback | one run failed: its history gives the request_id and the founder adds the row while the scenario is off; Make itself is down: a row with an empty request_id, ON HOLD, until Make works again |
| Fallback needs | ['Google Forms', 'Google Sheets'] |
| Cost | free plan includes 1,000 credits a month; a new YES uses 3 here (trigger, search, add) and 1 in Find request, 4 in all; a NO uses 1; a repeated run that finds the row uses 2; a failed run is an estimate, because the page does not state it (read 2026-12-24) |
| One scenario per run | True |
| Before the first run | ['scenario name', 'form', 'tracker', 'run_id', 'the other scenarios are off'] |
| Recovery contract | no more than one row at any moment; exactly one row after successful recovery |
| Zero result | {'signal': 'Total number of bundles', 'operator': 'numeric, equal to', 'value': 0, 'official_page': 'https://apps.make.com/linkedin-lead-forms-use-case, read 2026-12-23: a search that finds nothing shows Total number of bundles 0, and the filter tests numeric equal to 0', 'also': 'forum of Make users, thread 114041, August to September 2026: three people report the same', 'reader_check': 'look at the output of the first run on an empty queue; without a line Total number of bundles 0 the design is not proven and the list is kept by hand', 'search_error': 'is not an empty result; no error handler may turn it into one'} |
| Evidence | sandbox execution by the reader; the publisher did not run it |

## What stays manual

- Payment reconciliation
- Refunds
- Plan approval
- Sending plans to customers

## Recovery drill (test BIZ-AT-18)

1. **Prepare the failure.** Turn the scenario off if it has a schedule, and wait until no run is in progress. Between Search Rows and Add a Row, insert the module **JSON**, **Parse JSON**. In its text field, type `this will fail`. Check that the filter "equal to 0" is still in front of it. Save.
2. **Cause it.** Submit a new response with permission YES and click **Run once**.
3. **See it.** Make shows an error. Open **History**, open the entry, and find the Response ID of the request. If there is no error, stop: your test has not begun.
4. **Look at the damage.** The answer is still in Google Forms. The Work queue has no row for it.
5. **Repair the scenario.** Delete the Parse JSON module, check that you have three modules and two filters again, and save.
6. **Search before you add.** Look for the Response ID in the Work queue. It is not there, so add the row by hand with that `request_id`.
7. **Repeat the run.** Choose **Run with existing data** and pick the run that failed. The search finds your row, and nothing is added.
8. **Count.** The Work queue has exactly one row with that `request_id`. Turn the schedule on again.
