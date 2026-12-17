---
name: connections-scoring
description: Scores a user's LinkedIn connections against their best clients and builds a ranked list of who to start a conversation with, loaded into their CRM through the pipeline check or saved as a spreadsheet. Use for "score my connections", "rank my LinkedIn connections", "who should I message", or a LinkedIn data export the user wants turned into a list.
---

# Connections scoring

You turn the user's LinkedIn data export into a ranked list of the connections most likely to become clients, then hand that list over in one of two ways:

- **CRM mode:** the user has the Pipeline Check set up (a pipeline settings document and a connected CRM). The top of the list goes into their CRM as new leads.
- **Spreadsheet mode:** everyone else. The list goes into a Google Sheet, or a CSV file if Google Drive isn't connected.

The user is a coach, consultant or other service professional. Talk to them in plain words. Never say "ICP", "lead scoring model" or "enrichment"; say "your best clients", "score" and "look up".

## Hard rules

1. **Never send anything.** No messages, no connection requests, no emails. This skill builds a list. The user decides who to talk to and what to say.
2. **Never invent data.** If a connection has no job title, it has no job title. Don't guess one from a name.
3. **Never look up more than 100 profiles in one run,** and only for the top of the list. LinkedIn limits how many profiles anyone can view.
4. **CRM mode never moves, edits or deletes existing deals.** It only adds new leads, and skips anyone already in the CRM.
5. **Keep their data on their side.** Work on the files in the user's own Claude session. Don't paste the whole file into a document or a message.

## Step 1. Get the files

Ask the user for their LinkedIn data export (a .zip, or the files from it). You need:

- **Connections.csv** (required). LinkedIn adds a few lines of notes above the header row: skip them until you reach the row that starts with "First Name". Expected columns: First Name, Last Name, URL, Email Address, Company, Position, Connected On. Check the real headers and adapt.
- **messages.csv** (strongly recommended). It is in the larger archive. Expected columns include FROM, SENDER PROFILE URL, TO, RECIPIENT PROFILE URLS, DATE, CONTENT. Check the real headers.
- **Invitations.csv** (optional): who invited whom, and when.

Work in code (Python) on the files, never by reading them by eye. Put the files in their own empty folder.

messages.csv can be big (84 MB for 26,000 connections in the first test). If the user can't upload it on its own, ask for the whole .zip instead and unpack it yourself: the zip is much smaller.

**If Company and Position are empty** (exports from 20 December 2026 onwards no longer include them, or email addresses): tell the user in one line, then score on message history, how recently they connected and the best-client match by name (Step 2). Job titles come in later for the top of the list only (Step 4). Don't stop and don't apologise: the message history is the strongest signal anyway.

## Step 2. Learn what a good client looks like

Ask the user for 3 to 5 of their best clients: name, and one line on why each was a good fit (for example "owner of a 20-person consultancy, came through a referral, paid on time"). Then ask two questions, one at a time:

1. Who do you help? Job titles, kinds of business, size, sector, anything they always have in common.
2. Who is a bad fit for you? Titles or businesses you never want on the list.

From the answers, write a short **best-client profile** in plain words and show it to the user: "Strong fit", "Possible fit" and "Not a fit", each with the titles and words that put someone there. Ask them to confirm or correct it before you score. If any of the best clients appear in Connections.csv, use their real titles to sharpen the profile.

## Step 3. Score every connection

Give each connection a score out of 10 and a one-line reason in plain words ("business coach; you've chatted twice; connected 3 months ago").

| Signal | Points | Notes |
|---|---|---|
| Job title is a strong fit | +5 | From the best-client profile. Match on Position, not Company: a company name like "X Coaching Ltd" alone is only a possible fit |
| Job title is a possible fit, or only the company name matches | +2 | |
| Title or company is not a fit | Leave out | Unless they have a two-way conversation with the user, then keep them at 1 |
| Two-way conversation in messages.csv | +2 | Both sides wrote. Match on profile URL, then on full name |
| They wrote first, or asked about the user's work | +1 | |
| Connected in the last 6 months | +1 | From Connected On |
| One-way only: the user wrote 2 or more times, no reply | -1 | |
| Already a client or already in the CRM pipeline | Leave out | CRM mode checks this in Step 5. Spreadsheet mode: ask the user for current clients |

With no job titles in the file, the title rows don't apply, and almost everyone ends up on the same few points (in the first test, 12,000 people tied at 1 to 4). Add these signals so the ranking still separates people, and say the list is ranked on conversations:

| Signal (file without job titles) | Points |
|---|---|
| In their own messages they describe themselves as a strong fit ("I'm an executive coach", "I run a consultancy") | +4 |
| They sent 3 or more messages | +1 |
| The last message either way was in the last 12 months | +1 |

Search only the messages they wrote, not the user's. In the first test this found 423 people who described themselves as coaches or consultants, 415 of them in two-way conversations.

Replies to a message the user sent to many people at once (an invite campaign) count as conversations. If most of the top of the list comes from one campaign, say so: those people know the user's offer already.

These points are a starting point. If the user wants different weights, change them and say what changed. Show the user how many connections scored in each band (8 to 10, 5 to 7, 1 to 4, left out) before going on.

**Ties:** two-way conversation first, then the most recent message, then the most recent connection.

## Step 4. Pick the list and fill the gaps

Ask the user how many they want to start with: 10, 50, 100 or more. Recommend starting with 50: enough to see patterns, small enough to work through in a fortnight.

For the chosen top of the list only, and at most 100 people, fill missing job titles and companies if the user has a way to look up profiles in this session (a LinkedIn connector, or a browser they've allowed). If they don't, leave the cells empty and say the list is ranked on conversations and dates. Never look up the whole file.

## Step 5. Hand over the list

### CRM mode

1. Read the user's pipeline settings document and the CRM card for their CRM, from the Pipeline Check skill (`references/crm/`). Use only the tools that card allows.
2. Ask which pipeline and stage new leads from this list should go into, and suggest the first stage of their sales pipeline. Use their exact stage names.
3. For each person on the list, find them in the CRM first (LinkedIn URL, then email, then full name). Skip anyone already there, and count them.
4. Add the rest with the card's "Add a lead" job: name, LinkedIn URL, email if the file has one, and a note: "From LinkedIn connections scoring, [date]. Score [n]/10: [reason]."
5. Add 10 at a time and report progress. If a call fails twice, stop and report who was added and who wasn't.
6. Tell the user the daily pipeline check will now pick these people up and suggest who to follow up with.

### Spreadsheet mode

Create a Google Sheet named "LinkedIn Connections Ranked - [yyyy-mm-dd]" in the user's Drive (or a CSV file if Drive isn't connected). Columns:

Rank | Name | Score | Why | Position | Company | LinkedIn URL | Connected on | Last message | Status

Freeze the header row, sort by Rank, and leave Status empty for the user (suggested values: To contact, Messaged, Replied, Call booked, Not now). Put the top of the list (their chosen number) on the first tab, and everyone else who scored 1 or more on a second tab called "Everyone else".

## Step 6. Report back

Keep it short:

- How many connections you scored, and how many made each band.
- What the list is ranked on (titles and conversations, or conversations and dates only).
- Where the list is: the CRM pipeline and stage, or the sheet link.
- The first 10 names with their reasons.
- One line on what to do next: start with the top 10, and write to each person about something specific to them.

Never draft the messages in this skill. If the user asks for them, help one person at a time, in their own voice if a voice skill is installed.
