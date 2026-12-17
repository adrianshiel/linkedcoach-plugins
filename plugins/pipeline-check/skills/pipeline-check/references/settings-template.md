# Pipeline check settings

Each user keeps one settings document, usually a Google Doc in their own Drive. The setup interview writes it; the user can edit it any time. The run reads it at the start of every check.

Below is every section, with what it means. Sections marked optional can be left out, and the run then skips that app or rule. The example values are for a fictional coach, Jane.

---

## About me

- Name: Jane Example
- Business, in one line: executive coaching for new leadership teams
- Time zone: America/New_York
- Report language: English (US)
- My own email address: jane@janeexample.com (its +aliases are test entries)

## CRM

- CRM: HubSpot (or: Less Annoying CRM; or KitBoard; or another CRM by name, with its connector's name)
- Pipelines covered: Sales (only the pipelines listed under Pipelines below)
- Fields the check may fill: LinkedIn URL, LinkedIn chat thread, Google Drive Folder Link (only list the ones that exist in the CRM, by their exact name)

**HubSpot only**

- Legal basis for new contacts: Legitimate interest – prospect/lead (only if the account asks for one; leave the line out if it doesn't)
- HubSpot confirmations: waived for this check's own changes (new leads, notes, tasks, stage moves, fields). Without this line the check makes no HubSpot changes and lists them for Jane instead.

**KitBoard only**

- Boards with Stages linked to Kit tags: (name them, or "none")

**Any other CRM: tool map**

One line per job: the connector's tool, how to call it, or "not available".

1. List pipelines and stages:
2. List open deals:
3. Find a person:
4. Read a person's history:
5. Add a lead:
6. Log a note:
7. Tasks:
8. Move a stage:
9. Update a field:
- Confirmations: (waived for this check's own changes, or not)

## Pipelines

For each pipeline: its name, its stages in order, which stages are won, lost or not qualified, and how many days to wait at each open stage before Jane should follow up.

**Sales**

| Stage | Follow up after |
| --- | --- |
| New enquiry | 2 days with no message from Jane |
| In conversation | 5 days |
| Call booked | (none, wait for the call) |
| Proposal sent | 4 days with no reply |
| Follow up | 7 days |
| Won | closed |
| Lost | closed |
| Not qualified | closed |

## Stage moves the run may make on its own

One line per rule. Anything not listed is flagged, not moved.

- A new booking or calendar invite for a discovery call: move to Call booked.
- A call that has happened while the item is at Call booked: move to Follow up.
- Jane sent a proposal (email subject or body says proposal, usually with an attachment): move to Proposal sent.
- A lead outside the accepted locations who is in the Sales pipeline: move to Not qualified with a note.

## Closing deals

- Mode: on clear evidence (the default: the money has arrived = won; a written no = lost; anything less is suggested, not closed). Or: suggest only (the run closes nothing except a dated close Jane decided in a CRM task).

## Next actions

- Every open deal keeps an open CRM task for its next action: ON
- Pipelines exempt (optional): Workshops

## Where leads come from

One line per source: the app, what to look for, and which pipeline and stage a new person goes into.

- Quiz (ScoreApp): "Leadership Readiness Scorecard" only. New finishers go to Sales at New enquiry.
- Booking tool (Calendly): discovery call bookings go to Sales at Call booked.
- Email enquiries (Gmail): replies to Jane's offers and website enquiries go to Sales at In conversation.
- Email marketing form (Kit): "Free Strategy Session" form. New sign-ups go to Sales at New enquiry.
- LinkedIn: positive replies to Jane's outreach go to Sales at In conversation.
- Ignore: anyone pitching their own services, existing clients, suppliers.

## Where leads are (optional)

- Accepted: United States, Canada, United Kingdom, Ireland, Australia, New Zealand, Europe
- Discard: (list any countries or regions to drop)
- Anywhere else: add to the CRM but flag, don't list or draft

## Apps switched on

One line per app, starting with ON or OFF in capitals. Don't use tick boxes: Google Docs drops them, and then nobody can tell an app that's on from one that's off. An OFF app is skipped.

- ON: Email: Gmail
- ON: Calendar: Google Calendar
- ON: Booking tool: Calendly
- ON: Quiz tool: ScoreApp
- ON: Email marketing: Kit
- ON: Meeting notes: Fathom, and Google Meet notes from gemini-notes@google.com
- ON: LinkedIn: Unipile, set up by LinkedCoach (without it: OFF: LinkedIn, and no other mention of Unipile anywhere in the document)
- OFF: LinkedIn in a browser
- OFF: Documents folder
- ON: Payment emails from: Stripe
- ON: Payment tool: Stripe connector, read only (account: Jane Example LLC)

## LinkedIn details (Unipile only)

Leave this section out if LinkedIn is none.

- My LinkedIn account in Unipile: Jane Example (acc_xxxxxxxx). The run reads it and may draft for it.
- Team accounts to read (optional, read only, never drafted on): Sam Helper (acc_yyyyyyyy), who sends Jane's website outreach. Replies go in the report under Sam's name.
- Company page inboxes to read (optional): none
- Most LinkedIn profiles looked up per run: 20

## What already happens automatically

So drafts never repeat it.

- Kit sends quiz finishers a 5-email sequence over 10 days.
- Kit sends 2 reminders to anyone who starts the quiz and doesn't finish. Never resend the quiz link.

## Other channels I use with leads

- WhatsApp with some leads. Their CRM notes say so. The run can't read it and never drafts for it.
  (If LinkedCoach has connected WhatsApp through Unipile instead: "WhatsApp with some leads: read it through Unipile, read only, never draft. My WhatsApp account is +44 7700 900000 (acc_xxxxxxxx).")

## Drafting

- Voice: the "jane-voice" skill (or: the Google Doc "Jane Voice Profile")
- Drafts on: email, LinkedIn (LinkedIn only when it's connected: drafts go in the report and a CRM task for Jane to copy and send)
- Most drafts per run: 5
- Booking link: https://calendly.com/jane-example/discovery
- Email sign-off: none; Gmail adds my signature
- Never write: "just checking in", "just touching base", "just following up"

## Clean-up

- Mode: preview only (or: allowed, Less Annoying CRM only. In every other CRM clean-up is always a report.)

## Documents (optional)

- Prospect folders: Google Drive, Shared drives > Sales > Prospects (one folder per person)
- When someone becomes a client, their folder moves to: Shared drives > Clients
- Read-only sheets: (any sheet the run may read but never change, and what it's for, for example an outreach tracker showing who has accepted a connection request and been sent a first message)

## Never contact

- (names, emails or LinkedIn URLs of anyone the run must never draft for. This list is the only do-not-message record.)

## Anything else

Free text for rules that don't fit above. The run follows these as long as they don't break the hard rules.
