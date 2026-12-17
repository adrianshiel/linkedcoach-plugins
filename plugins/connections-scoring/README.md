# Connections Scoring

Claude scores your LinkedIn connections against your best clients and gives you a ranked list of the people most likely to become clients, with a plain-words reason for each. It never sends anything: you decide who to talk to and what to say.

## What's in it

- **connections-scoring:** reads your LinkedIn data export, learns what a good client looks like from 3 to 5 of your best ones, scores every connection out of 10, and hands over the list.

## Two ways to get the list

- **Into your CRM:** if you use the Pipeline Check plugin, the top of the list goes into your CRM as new leads, and the daily check picks them up from there.
- **As a spreadsheet:** everyone else gets a Google Sheet (or a CSV file if Google Drive isn't connected).

## What you need

- A Claude Pro plan or above.
- Your LinkedIn data export. In LinkedIn, go to **Settings & Privacy**, then **Data privacy**, then **Get a copy of your data**, and request the larger archive. It arrives by email within 24 to 48 hours. You need Connections.csv, and messages.csv makes the scoring much better.
- Google Drive connected in Claude for the spreadsheet, or the Pipeline Check set up for the CRM.

Exports made from 20 December 2026 onwards no longer include job titles or companies. The skill still works: it ranks on your conversations and dates instead.

## Getting started

Install the plugin, start a new chat, attach your export and say "score my connections".
