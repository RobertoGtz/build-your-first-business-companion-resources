# Setup Instructions

*Build Your First Business with AI. Companion resource, version 1.2.0. Chapters: 8-14, 21.*

## Before you start

1. Use invented people, the Stripe sandbox and messages to yourself. Nothing here opens a real business.
2. Keep one tracker, one form and one folder for each run, and name them with the run, such as RUN-001. Real customers get new, empty ones.
3. Dates are written year-month-day with a 24-hour clock, such as 2027-01-24 17:00, and money is in US dollars. In Google Sheets, open File, Settings and choose United States and your time zone.

## Put the tracker in Google Sheets

1. Upload `firstbiz-business-tracker.xlsx` to Google Drive.
2. Open it with Google Sheets, then choose File, Save as Google Sheets.
3. In Share, keep general access on Restricted.
4. Type only in the yellow cells. Do not type in Two gates, Order check, Checks, Dashboard below line 9 or Field guide: they calculate.
5. In Dashboard, write the first day, the last day, the cutoff (date and time) and the experiment.

## Connect the form

1. In Google Forms, open Responses and choose your tracker as the destination. Google adds its own tab with the answers.
2. The tab called Form responses in this file is only a picture of that. Delete it when yours appears.

## Connect the automation

1. Follow Chapter 14. The key is `request_id`, the Response ID of Google Forms. Never use a row number.
2. Before you trust it, look once at an empty search: Search Rows must show "Total number of bundles: 0" and Add a Row one new row.
3. A task has a code, not a name. Use the second scenario of Chapter 14, Find request, to open the answer, then write the lead_id.
4. Turn the scenario off before you add a row by hand.
5. Use one scenario for each run: clone it, choose the new form, the new tracker and the new run_id, and turn the old one off.
6. Turn on Keep data confidential before the first real answer.

## Check that it works

1. Open `firstbiz-tracker-example.xlsx`. Its Dashboard shows net payments of 50, and 3 of 4 plans on time among those due.
2. In your own file, every line of Checks that says "Must be 0" is 0. Fill in order_hold for every order: an empty cell stops the order.
3. Change one plan to REFUNDED in a copy. Two gates must say STOP for it, and only for it. Order check then asks you to correct the order.
4. `firstbiz-synthetic-fixtures.xlsx` has complete invented people and the result you should see for each.

The formulas were calculated by the program that made these files and compared with the book. The files have not been opened in every version of Google Sheets, Excel or Numbers. If a cell shows an error, tell the publisher and use the tables in the book.
