# Setup Instructions

*Build Your First Business with AI. Companion resource, version 1.0.0. Chapters: 8-14, 21.*

## Before you start

1. Use invented people, the Stripe sandbox and messages to yourself. Nothing here opens a real business.
2. Keep one tracker file for each run and name it with the run, such as RUN-001. Real customers get a new, empty file.

## Put the tracker in Google Sheets

1. Upload `firstbiz-business-tracker.xlsx` to Google Drive.
2. Open it with Google Sheets, then choose File, Save as Google Sheets.
3. In Share, keep general access on Restricted.
4. Type only in the yellow cells. Do not type in Send gate, Order check, Checks, Dashboard below line 8 or Field guide: they calculate.
5. In Dashboard, write the first day, the last day and the experiment.

## Connect the form

1. In Google Forms, open Responses and choose your tracker as the destination. Google adds its own tab with the answers.
2. The tab called Form responses in this file is only a picture of that. Delete it when yours appears.

## Connect the automation

1. Follow Chapter 14. The key is `request_id`, the Response ID of Google Forms. Never use a row number.
2. Turn the scenario off before you add a row by hand.

## Check that it works

1. Open `firstbiz-tracker-example.xlsx`. Its Dashboard shows net payments of 50 and 3 of 4 plans on time.
2. In your own file, every line of Checks that says "Must be 0" is 0.
3. Change one plan to REFUNDED in a copy. Send gate must say STOP for it, and only for it.

The formulas were calculated by the program that made these files and compared with the book. The files have not been opened in every version of Google Sheets, Excel or Numbers. If a cell shows an error, tell the publisher and use the tables in the book.
