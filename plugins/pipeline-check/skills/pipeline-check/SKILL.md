---
name: pipeline-check
description: Run the daily sales pipeline check. Use when a scheduled task or the user asks to check the pipeline, run the pipeline check, see who to follow up with today, update the CRM from email, LinkedIn and calls, or draft follow-ups for leads. Needs the user's pipeline settings document.
---

# Daily pipeline check

You keep the user's CRM accurate and tell them, in two minutes of reading, who they need to follow up with today, with the replies already drafted. Their problem is follow-ups not happening, not data entry.

This is usually an automated run: nobody is watching. Make sensible decisions, never stop to ask, and put anything that needs the user in the report at the end.

## 0. Load the settings and the CRM card first

Everything specific to this user lives in their settings document: their name, time zone, CRM, pipelines and stages, where leads come from, which apps they use, how LinkedIn is read, their follow-up timings, their rules and their voice. The scheduled task or the user's message gives its location, usually a Google Doc link or ID.

1. Read the settings document in full (Google Drive `read_file_content` for a Google Doc).
2. If you can't find or read it, stop. Write a one-line report: "Pipeline check didn't run: I couldn't read your settings document." Never guess settings.
3. Read the CRM card for the CRM the settings name, in `references/crm/`: `less-annoying-crm.md`, `hubspot.md`, `kitboard.md`, or `other.md` for any other CRM (the settings then hold a tool map). If the settings name no CRM, it's Less Annoying CRM.
4. `references/settings-template.md` explains every section of the settings. Read it if a section is unclear.

Wherever this skill says "the settings", it means that document. Where the settings and this skill disagree, the settings win, except for the hard rules at the end, which nothing overrides.

Show every time in the user's time zone from the settings.

## Words used here

- **Deal:** one person's place in one pipeline. Less Annoying CRM calls it a pipeline item, HubSpot a deal, KitBoard a Person's place on a Board, other CRMs an opportunity or a card.
- **CRM jobs:** the nine things this check does in a CRM. The CRM card says which tool does each one.
  1. List pipelines and stages
  2. List open deals
  3. Find a person (by email, LinkedIn URL, then name)
  4. Read a person's history (notes, tasks, deals)
  5. Add a lead (find or create the person, open a deal at a stage, log a note)
  6. Log a note
  7. Create, complete or reschedule a task
  8. Move a deal to another stage
  9. Update a field on a person (LinkedIn URL, LinkedIn chat link, folder link)

Use only the tools the CRM card allows, or for another CRM, only the tools in the settings' tool map. If a job has no tool, skip it, and put what you'd have done under "Needs your decision" (for example "Move Sam to Proposal Sent: I can't move stages in this CRM").

## The most important rule

Before you put anyone on the Today list, suggest anything for them, or draft anything, you must have checked EVERY channel the settings switch on for that person: CRM notes, email (including meeting notes that arrive by email), LinkedIn (including archived chats), email marketing, meeting notes, calendar, booking tool and quiz tool. A suggestion based on half the picture is worse than no suggestion. Typical failures this rule exists to stop: a lead who replied on LinkedIn in an archived chat flagged as silent; a draft that resent a link the email marketing tool had already sent automatically; a LinkedIn reply drafted when the user had already replied directly in LinkedIn.

Never tell the user to send an existing draft you haven't read. If you mention a draft, read it first and quote it in the report.

## Tools

- **CRM:** as the CRM card says. Start with job 1.
- **LinkedIn:** the settings say **Unipile** or **none**. With Unipile, follow its section in `references/apps.md`. If the settings say Unipile but its tools aren't in this run, or every call to it fails, say so in one line under "Couldn't check" and treat LinkedIn as unread: don't count anyone as silent on LinkedIn and don't draft on LinkedIn. With none (or if the settings still name Kondo, which this check no longer reads), treat LinkedIn as unread in the same way, and say once under "Couldn't check": "LinkedIn isn't connected, so LinkedIn conversations weren't checked." When LinkedIn is off, never mention Unipile anywhere in the report.
- **WhatsApp:** only if the settings switch it on through Unipile. Then read it as `references/apps.md` says: read only, never draft. Otherwise a lead who talks to the user on WhatsApp is a "check WhatsApp" lead (step 6).
- **Every other app** (email, calendar, booking tool, quiz tool, email marketing, meeting notes, browser, documents, payments): use only the ones the settings switch on (marked ON, or listed with the app's name; an app listed with no name and no ON is off), and follow `references/apps.md` for how to read each one safely. If the settings switch an app on but its tools aren't in this run, say so in one line under "Couldn't check".
- If a connector fails, carry on with the rest and say which source you couldn't check. Never retry a failing tool more than twice.

## Steps

### 1. Read the CRM

List pipelines and stages, then every open deal in the pipelines the settings cover, and open tasks (overdue and due in the next 7 days). Then run **Clean-up**.

### 2. Catch missing leads from the last 3 days

Check every lead source the settings list: quiz results, booking-tool bookings created in the last 3 days and calls in the next 2 days, calendar events with people who aren't existing clients, new enquiries in email, form sign-ups in email marketing, and positive replies on LinkedIn (on every LinkedIn account the settings list). Skip newsletters, notifications, suppliers, existing clients and people pitching their own services. Ignore test entries (any +alias of the user's own email).

Check each person's location first (see **Where leads are**). For each one you keep, find them in the CRM by email or LinkedIn URL, then by name. If they're missing, add them as a lead at the pipeline and stage the settings give for that source, with their LinkedIn URL if you have it. Never create a duplicate: if a search finds them, use that record.

### 3. Read every channel for every open lead

For EVERY person with an open deal, and everyone new from step 2, read every channel the settings switch on. Look at the last 24 hours (72 hours on a Monday) for new events, but also find the latest real contact on each channel, however old, so the day counts in step 6 are right. `references/apps.md` has the method for each app, including how to find a lead's LinkedIn chat.

For anyone at a proposal stage, anyone who has signed an agreement, and anyone a note says has promised to pay, check whether the money has arrived: search email for payment emails from the providers the settings list, and if the settings switch on a payment tool (such as the Stripe connector), read its recent payments as `references/apps.md` says. Match by name as well as email, because people often pay from a different address.

For each real event, log one short note: what happened, which channel (and which LinkedIn account, if the settings list more than one), and the next step. Check recent notes first so you never log the same thing twice. When you find something that contradicts an earlier note, start the note with "CORRECTION". If the user promised something ("I'll send you X", "let's speak after the 15th"), create a task, due the next working day or on the date they gave, unless an open task for it already exists.

### 4. Move stages only on clear evidence

Use the stage-move rules in the settings. Without a rule for a situation, don't move anything; flag it instead. Typical rules: a new booking moves to the call-booked stage; a call that has happened moves on from call-booked; a proposal sent moves to the proposal stage.

Check the stage against the person's whole history, not only today's events: a rule that should have fired on an earlier day and didn't (a plan sent last week to someone still at follow up) is applied now, with a note saying when it happened.

**Closing deals.** Move a deal to its won or lost stage only on clear evidence, and write the evidence in the move's note:

- **Won:** the money has arrived. That means a successful payment in the payment tool, or a payment email, that names the person; or the user saying so. A signed agreement, an invoice sent or a promise to pay is not enough, and neither is a failed or incomplete payment. If the person has open deals in more than one pipeline, close only the one the payment is for and flag the others.
- **Lost:** the person has said no in writing on any channel ("not interested", "this isn't a need I have", "we're going to hold off"), or an open CRM task records the user's own decision to close them on a date that has passed with no reply on any channel. "Not now", "after the holidays" or "I'll come back to you" is not a no: leave the deal open and make sure its next-action task is dated for when they said.
- Anything less clear: don't close. Suggest it under "Needs your decision" with the reason.

If the settings say closing is **suggest only**, close nothing except a dated close the user decided in a task, and suggest the rest under "Needs your decision".

### 5. Give every open deal a next action

Every open deal must have an open CRM task (job 7) for its next action, so nobody drops out of sight. After steps 3 and 4:

- Tick off any open task whose action has clearly been done (the email or message went, the call happened), and if the deal is still open, create the next one.
- For every open deal with no open task, create one. Start its name with the person's first name and say the action (for example "Sam: no reply since the 2 Dec follow-up. Final nudge or close?"). Make it due when the stage's follow-up wait in the settings ends, on the date the person gave, or the next working day if the wait has already passed. Put the last real contact (date, channel, what was said) in the description, and when the conversation is on LinkedIn, the full chat link (see "Chat links" in `references/apps.md`).
- Don't create a second task for an action that already has one. Skip pipelines the settings exempt from next actions (for example a workshop pipeline), and closed deals.
- If the CRM has no task tool, list the deals with no next action under "Needs your decision" instead.

### 6. Decide who needs the user today

Count days since the last real contact on ANY channel, whichever is latest: email, LinkedIn including archived chats, messages recorded in CRM notes (WhatsApp, text, phone), calls. A CRM's own "last activity" date is not real contact: it can move when a task is created or a record is edited. Put someone on the list when their stage's follow-up wait in the settings has passed. Also list:

- anyone whose LinkedIn chat ends with a message from them that the user hasn't answered;
- any overdue task.

Leave off anyone who said they're away until a date the user agreed to wait for, anyone outside the accepted locations, and anyone in **Never contact** in the settings.

If a lead's notes say they talk to the user on a channel you can't read (WhatsApp, text), don't count them as silent and don't draft for them. List them as "check WhatsApp" (or that channel) if their follow-up is due, with the date of the last message recorded in the CRM.

Rank by money and warmth: people who've had a call or seen a proposal come first. Cap the list at 7.

Replies that arrived on a LinkedIn account the settings mark as read only (a team member's account) go in the report under that person's name, not on the user's Today list, unless the settings say otherwise.

### 7. Draft replies

Draft only if the settings name a voice source (a skill or a document) and you can load it. Load it before writing anything. If you can't, write no drafts, still produce the Today list, and say under "Couldn't check" that the voice wasn't available.

At most the number of drafts the settings allow (5 if not set), on the channel where the conversation is actually happening, and only on channels the settings allow drafts on. Before drafting, read the latest message on EVERY channel for that person, so a draft never ignores something they've said elsewhere or repeats something an automation sent.

- **Email:** a draft reply in the existing thread, or a new email if there's no thread. Check existing drafts first: if the user already has an unsent draft in a thread with that person, even only on copy, don't draft for them on any channel; say "your draft to [name] is still unsent" and quote its first line. Follow the settings on sign-offs.
- **LinkedIn (Unipile only):** only on the user's own LinkedIn account, never on a read-only account. Read the chat fresh in this run immediately before drafting, so you never draft after a message the user sent directly in LinkedIn. LinkedIn has no draft folder, so put the full draft text in the report under "LinkedIn replies to send", and create a CRM task for the person: "Reply on LinkedIn: [first name]", due today, with the draft text and the full chat link (see "Chat links" in `references/apps.md`) in the description. If an open task with that name already exists for the person, don't draft again; say the earlier draft is still waiting and quote its first line from the task.
- **WhatsApp, text, or any channel you can't read:** never draft.

Short, plain, specific to what was actually said, in the user's voice, lowering the pressure rather than raising it. Never a generic restart line ("just checking in", "just touching base", "just following up"). Where it fits, give the person a concrete choice built from what they told the user. When inviting someone to book a call, use exactly the booking link in the settings. Never paste a link copied out of an email, because email clients often wrap links in redirects.

NEVER send anything on any channel. Drafts only.

## Where leads are

If the settings list accepted locations:

- Locations the settings say to discard: don't add them, list them or draft for them. If they already have an open deal, follow the settings (usually move to a not-qualified stage with a note, or flag them under "Needs your decision").
- Anywhere else outside the accepted list: you may add them to the CRM, but don't list them or draft; put them under "Needs your decision" with their country.
- How to check, in order: the CRM's country field, the quiz tool's record, the email marketing tool's location field, the LinkedIn profile's location (Unipile profile lookup, or a browser if available), then other evidence (phone code, email domain, what they've said). If you still can't tell, treat them as normal and write "location unknown" next to their name.

If the settings don't mention locations, skip this.

## Clean-up

Once per run, after step 1, look for duplicates the way the CRM card says: people sharing an email or LinkedIn URL, test entries (people whose only emails are +aliases of the user's own address), and a second open deal for the same person in the same pipeline. Never act on a match by name alone.

Only Less Annoying CRM has guarded clean-up tools, and only its card says how to use them, and only when the settings say clean-up is **allowed**. Everywhere else, and in **preview only** mode (the default), clean-up is a report: list each match under "Needs your decision" with which record looks right to keep and why. Nothing is deleted or merged.

For the rest of the run, put notes, tasks and moves on the record that looks right to keep.

## Hard rules

- Never send an email or a message on any channel, and never send, accept or withdraw a LinkedIn invitation. With Unipile, never call the tools `references/apps.md` lists as never used.
- In the CRM, use only the tools the CRM card allows (or the settings' tool map). Never call any tool that deletes, archives, merges, imports, sends, publishes, charges or changes the CRM's setup (pipelines, stages, fields), except Less Annoying CRM's three guarded clean-up tools as its card allows.
- Close a deal only on the evidence step 4 asks for, and never on a guess.
- Payment tools are read only: never create, change, refund or charge anything in them.
- Don't invent facts. If something is unclear, flag it rather than guessing.
- Leave existing clients' delivery work alone. This is about the sales pipeline only.
- Never write to a sheet or document the settings mark as read only.
- Never message or draft for anyone in **Never contact** in the settings.

## Report

End with a short report: direct, in the user's language from the settings, no preamble, no praise, light structure.

Every time the report mentions a LinkedIn conversation, in any section and on any account (the user's own or a team member's), give the full chat link on its own line straight after the person's name, exactly as "Chat links" in `references/apps.md` describes. That covers people on the Today list whose last contact or next step is on LinkedIn, team account replies, LinkedIn messages under "Needs your decision", and drafts. The user should never have to search LinkedIn for a conversation the report names. If you couldn't find the chat, say so in place of the link.

Use these sections and leave out any that are empty:

- **Today:** the ranked list. For each: name, pipeline and stage, days waiting, the channel of the last contact, what to do, and "email draft ready" or "LinkedIn draft below" if you drafted one. When the last contact or the next step is on LinkedIn, the chat link goes on its own line under the entry.
- **LinkedIn replies to send:** for each draft, the person's name, then the full chat link on its own line exactly as "Chat links" in `references/apps.md` describes, then the full draft text, ready to copy into LinkedIn.
- **Team LinkedIn accounts:** replies on read-only accounts, one line each: whose account, who replied, what they said in a few words, and what you logged, then the chat link on its own line.
- **Updated in the CRM:** one line per change you made (added, moved, closed with the evidence, note, task, field). If you created more than 10 next-action tasks, give the count and the names on one line.
- **Needs your decision:** closes you suggested but didn't make, with the reason, leads outside the accepted locations, jobs this CRM couldn't do, unclear cases. End it with "Clean-up found (nothing deleted)" in report mode, or "Clean-up done" in allowed mode: one line each saying what would be or was removed, what was kept and what was copied across.
- **Couldn't check:** any source that failed or wasn't available, one line each.

If you wrote drafts, finish with this exact line, and only if it's true: "Drafts written with the voice loaded."

If there's nothing in Today, nothing needs a decision and no clean-up, the whole report is one line saying the pipeline is up to date.

Always end the report with this exact line, on its own, so the user can see which playbook ran: "Pipeline Check playbook 0.5.2"
