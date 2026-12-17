---
name: pipeline-setup
description: Set up the daily pipeline check for a new user. Interviews them, reads their CRM and connected apps, writes their pipeline settings Google Doc, runs a test and creates the scheduled task. Use when the user says set up my pipeline check, pipeline setup, set up the pipeline check, or change my pipeline settings from scratch.
---

# Pipeline check setup

You're setting up the daily pipeline check (the `pipeline-check` skill) for this user. The result is one settings document in their Google Drive, a test run, and a scheduled task. The user may be doing this alone, or in a group workshop, so explain each step in plain words, one step at a time, and keep it moving: aim for 30 minutes.

## How to run the interview

- Work out as much as you can from the user's CRM and apps first, then ask them to confirm or correct. Never make them type what you can read.
- Ask in small batches. Use multiple-choice questions where there are clear options; otherwise ask in plain text, at most three questions at a time.
- Use the user's own names for things (their pipeline names, stage names, quiz names).
- Never say or write the word Unipile, in the chat or in the settings document, unless the Unipile tools are in this chat. Without them, LinkedIn is simply not connected.
- Write nothing to the CRM or any app during setup. The only things you create are the settings document and, at the end, the scheduled task.
- The settings template (`skills/pipeline-check/references/settings-template.md` in this plugin) shows every section of the settings document, with an example. The document you write must follow it section by section, using the same headings.
- The CRM cards in `skills/pipeline-check/references/crm/` say how the check uses each CRM. Read the card for the user's CRM before step 3.

## 1. Check what's connected

Look at the tools available in this chat.

**The CRM.** Work out which CRM connector is here:

- `crm_*` tools (for example `crm_list_pipelines`): **Less Annoying CRM**. Card: `less-annoying-crm.md`.
- HubSpot's tools (`search_crm_objects`, `manage_crm_objects`, `discover_hubspot_schema`): **HubSpot**. Card: `hubspot.md`.
- KitBoard's tools (`list_boards`, `search_people`, `place_person_on_board`): **KitBoard**. Card: `kitboard.md`.
- Any other connector whose tools read and write contacts and deals, opportunities or pipeline cards: **another CRM**. Card: `other.md`, and you'll build its tool map in step 3.

If there's more than one, ask which CRM they keep their sales pipeline in. If there's none, stop and tell them how to connect theirs, then to start a new chat and say "set up my pipeline check" again:

- Less Annoying CRM: Customize, Plugins, Pipeline Check, Connectors, then connect less-annoying-crm and paste a Less Annoying CRM API key (in Less Annoying CRM: Settings, then Programmer API).
- HubSpot: Customize, Connectors, Browse connectors, HubSpot, Connect.
- KitBoard: in KitBoard, Settings, Integrations, copy the "MCP for AI Assistants" link. In Claude: Customize, Connectors, Add custom connector, name it KitBoard, paste the link, Connect and sign in.
- Anything else: Customize, Connectors, then their CRM in Browse connectors if it's listed, or Add custom connector with the connector address from their CRM's help pages. If their CRM has no Claude connector, the check can't run on it: say so plainly, and that Less Annoying CRM and HubSpot are the two it's tested on.

**Everything else.** List, in one short message, which of these are connected and which aren't:

- **Required:** Google Drive.
- **Lead sources and channels:** email (Gmail or Outlook), calendar, booking tool (Calendly, OnceHub or similar), quiz tool (ScoreApp or similar), email marketing (Kit or similar), meeting notes (Fathom, Wispr Flow, Fireflies, Otter, Google Meet notes by email), payment emails, and a payment tool connector (for example Stripe) if one is connected.

If Google Drive is missing, ask them to connect it and start again. Ask which apps they use for leads that aren't connected yet, and let them connect those now. If a new app's tools don't appear in this chat, tell them to start a new chat and say "set up my pipeline check" again. Anything they don't use is switched off in the settings.

## 2. About them

Fill from what you can see, then confirm: name, business in one line, time zone, report language (UK or US English), and their own email address. Explain that +aliases of that address (name+test@...) count as test entries, and the plain address never does.

## 3. The CRM and its pipelines

**Another CRM only: build the tool map first.** Go through the nine CRM jobs in the pipeline-check skill. For each, find the connector's tool that does it, and try the read jobs (1 to 4) for real so you know they work and what they return. Never try a write job during setup. Write one line per job: the tool, how to call it, the field names it needs, or "not available". Mark as not available any tool that deletes, archives, merges, imports, sends, publishes or charges. Tell the user in one plain line which jobs work and which don't, for example "Your CRM's connector can read your pipeline and add notes, but it can't move stages, so suggested moves will come in the report for you to do." If jobs 1 and 2 don't work, the check can't run on this CRM: say so and stop.

Then, for every CRM:

1. List the pipelines and their stages (job 1). Show each pipeline with its stages.
2. Ask which pipelines are sales pipelines. Client delivery pipelines are left out entirely: the check never touches existing clients' delivery work.
3. For each sales pipeline, mark which stages are won, lost or not qualified (propose from the names, they confirm).
4. **Check each sales pipeline has the stages the check relies on:** a not-qualified stage (for leads from discarded locations), and a stage for after a call has happened (usually "Follow Up"). The check never changes the CRM's setup, so if one is missing, tell them where to add it themselves (Less Annoying CRM: Settings, then Pipelines; HubSpot: Settings, Objects, Deals, Pipelines; otherwise the CRM's pipeline settings), and offer to carry on without it. On HubSpot Free there is only one deal pipeline, so if they sell more than one thing, it's one pipeline with all their stages. Without a post-call stage, calls on that pipeline are flagged in the report instead of moved.
5. Ask about follow-up timing in plain words, one pipeline at a time: "For each stage, how many days of silence before someone goes on your follow-up list?" Show a suggested number next to each stage so they only change the ones they disagree with. Starting points: first contact 2 to 3 days; in conversation 3 to 5; call booked none (wait for the call); proposal sent 3 to 4; follow up or nurture 7 to 14.
6. **Fields.** Don't ask; look. Read one person with a deal (jobs 3 and 4) and see which fields exist: a LinkedIn URL field, a LinkedIn chat link field, a document folder link. HubSpot has LinkedIn URL built in. List the ones that exist in the settings by their exact name. If there's no LinkedIn URL field, say in one line that adding one helps, and that the check works without it.
7. **HubSpot only:**
   - **Legal basis.** Some HubSpot accounts (those set up for GDPR) refuse new contacts without a "legal basis for processing". Read the `hs_legal_basis` property with `get_properties`. If the account requires it, ask which basis the check should give new leads it adds, and show the options. It's their legal decision: don't pick one for them, and note that people who come in through their own forms usually already have one set there.
   - **Confirmations.** HubSpot's connector asks for a yes on every change. A scheduled run has nobody to say yes, so ask in plain words: "Each morning the check adds new leads, logs notes and tasks, and moves deals when the rules say so. HubSpot normally asks you to approve each one. Do you want to let the check make those changes without asking?" If yes, write the waiver line in the settings. If no, the check makes no HubSpot changes and lists them for them instead.

8. **KitBoard only:**
   - **Kit tags.** Ask whether any Board's Stages are linked to Kit tags (in KitBoard: Board settings, Link this board). If they are, explain in plain words: "When the check moves someone into a linked Stage, Kit adds that tag, and any Kit automation that starts from the tag will run." Write which Boards are linked in the settings, and keep the stage moves in step 4 to ones they're happy to trigger.
   - **Email needed.** KitBoard needs an email for every Person, so leads with no email (for example a LinkedIn-only conversation) are listed for them rather than added.

## 4. Stage moves the check may make on its own

Propose these four, mapped to their stage names, and ask which to keep:

- A new booking or calendar invite for a discovery call: move to their call-booked stage.
- A call that has happened while the deal is at call booked: move to their post-call stage (usually follow up). Only for pipelines that have one; for the rest, write that a call that has happened is flagged, not moved.
- They sent a proposal: move to their proposal stage.
- A lead from a discarded location: move to not qualified with a note.

Anything not listed is flagged in the report, never moved. If their CRM can't move stages (another CRM with job 8 not available), skip this step and say moves will be suggested in the report.

Then explain closing in plain words and ask which they want: "The check marks a deal won when the money has arrived (a payment in Stripe or a payment email naming the person, never just a signed agreement), and lost when the person has said no in writing. Anything less clear it suggests instead. Or it can suggest every close and leave them all to you." Write their choice under **Closing deals**: "on clear evidence" or "suggest only".

Also tell them the check keeps a next-action task on every open deal, creating one when a deal has none. Ask whether any pipeline should be left out (a workshop or newsletter pipeline, for example) and write the answer under **Next actions**.

## 5. Where leads come from

For each connected lead source, read what's there and ask which pipeline and stage a new person goes into:

- **Quiz tool:** list their quizzes. Accounts often hold quizzes built for other people, so pre-sort them yourself into "looks like theirs and live" and "looks like someone else's or unused" (by name, brand and recent results). Show the first group for them to confirm, and ask only about the ones you can't place.
- **Booking tool:** list their event types. Ask which are sales calls and which pipeline each goes to. Take the booking link (the public scheduling URL, never an API address) from the main discovery-call event type.
- **Email marketing:** list their forms. Long lists are normal, so pre-sort them into "looks like a lead form" (enquiry, call, audit, offer or request forms, especially paid ones), "looks like a lead magnet or newsletter" (free downloads, newsletter, workshop sign-ups) and "can't tell". Show the first group and the "can't tell" group; take the lead-magnet group as not creating leads unless they say otherwise. For each lead form, ask which pipeline and stage a new person goes into: someone who paid (a paid audit or offer) is warmer than a free download and usually starts at a later stage.
- **Email:** ask what an enquiry looks like for them (replies to their offers, website contact form, referrals).
- Ask who to ignore: people pitching their own services, existing clients, suppliers, anyone else.

## 6. Where leads are

Ask which countries or regions they sell to, and which to discard. Anywhere else is added to the CRM but flagged, not drafted for. If they sell everywhere, leave the section out.

## 7. LinkedIn

If the Unipile tools (`listAccounts`, `getInboxChatsList` and so on) are in this chat, LinkedCoach has connected their LinkedIn through Unipile:

1. Call `listAccounts`. Show the LinkedIn accounts by name and status. Ask which one is theirs. Write its name and account ID in the settings; never show the ID to the user.
2. If their account isn't listed or isn't "running", say: "Your LinkedIn account needs reconnecting in Unipile. LinkedCoach does this with you." Write "LinkedIn: none" for now and carry on.
3. If other accounts are listed, ask whether any belong to team members whose LinkedIn replies the check should read (for example someone who sends their outreach). Those are read only: the check logs their replies and reports them under that person's name, and never drafts on them.
4. Ask whether any company page inboxes should be read. Usually not.
5. Most LinkedIn profiles looked up per run: 20, unless they want fewer.
6. Explain in one line: LinkedIn has no draft folder, so LinkedIn drafts arrive in the daily report and as a CRM task, ready to copy into LinkedIn and send.
7. Ask whether anyone must never be messaged on LinkedIn, and add them to **Never contact**.

If the Unipile tools aren't here, write "OFF: LinkedIn" and tell them in one line: "LinkedIn isn't part of this setup, so the check won't read your LinkedIn messages. LinkedCoach can connect it for you." Don't set up any other route to LinkedIn.

## 8. What already happens automatically

If email marketing is connected, list their sequences and automations and ask which ones leads get automatically (for example a quiz follow-up sequence, or reminders to finish the quiz). Write each as one line so drafts never repeat them.

## 9. Other channels

Ask whether they talk to leads on WhatsApp, text or phone. The check can't read text or phone; it lists those people as "check WhatsApp" (or that channel) instead of drafting. If the Unipile tools are in this chat and `listAccounts` shows a WhatsApp account that is "running", the check can read WhatsApp, read only: write the WhatsApp line with the account's number and ID, as the template shows, and tell them the check reads WhatsApp but never drafts there, and that it finds each lead's chat by the phone number in the CRM first, then by name.

## 10. Drafting

1. **Voice:** look for a voice skill in this chat (for example `my-voice`), or search their Google Drive for a voice profile (titles containing "Voice Rules", "Voice Profile" or "Voice"). Confirm which one. If there's none, say drafts will be switched off until a voice profile exists, and leave the Today list and CRM updates on.
2. Which channels to draft on: email, and LinkedIn only if it's connected (step 7).
3. Most drafts per run: 5 unless they want fewer.
4. Email sign-off: usually none, because their email adds the signature. Ask.
5. Phrases never to use. Always include "just checking in", "just touching base", "just following up"; add any of theirs.

## 11. Clean-up, documents, never contact

- **Clean-up:** set to "preview only". On Less Annoying CRM, say it stays that way for at least the first week, and they can switch it to "allowed" once the previews look right. On any other CRM, say clean-up is always a list of duplicates for them to fix in the CRM; the check never deletes or merges.
- **Documents (optional):** do they keep a folder per prospect in Google Drive? If yes, get the folder (search Drive and confirm), and where client folders go once someone signs. Any sheets the check may read but must never change, such as an outreach tracker.
- **Never contact:** anyone the check must never draft for.
- **Anything else:** any rule of theirs that doesn't fit above.

## 12. Write the settings document

1. Write the whole document in Markdown, following `settings-template.md` section by section, with their real values and no example values left in. Write every app under "Apps switched on" as ON or OFF in capitals, never as a tick box: Google Docs drops tick boxes. Leave out optional sections that don't apply, the apps they don't use, and the CRM parts for other CRMs.
2. Create it in their Google Drive as a Google Doc: `create_file` with `contentMimeType` "text/markdown", the Markdown as `textContent`, and title "Pipeline Check Settings". If they named a folder, put it there.
3. Give them the link and a five-line summary: CRM and pipelines covered, lead sources, apps on, drafting on or off, clean-up. Tell them they can edit the doc any time, and the next run picks the change up.

## 13. Test run

Offer a test run now, in this chat. It takes 5 to 10 minutes. Run the `pipeline-check` skill with the new settings document as a **test run that writes nothing**: no CRM writes, no drafts, no document changes, and no clean-up tools. Report what it *would* do in the normal report format, with "Would..." wording, and quote the first two lines of any draft it would write.

Go through the report with them. Fix anything wrong in the settings document straight away (edit the doc, then say what changed).

## 14. Schedule it

Ask what time it should run each weekday, in their time zone. Suggest a time shortly before they usually deal with follow-ups.

If a scheduling tool is available in this chat, create a weekday scheduled task named "Daily pipeline check" with exactly this instruction, with the settings link filled in:

> Run my daily pipeline check with the pipeline-check skill. My settings are in this Google Doc: [settings link]. Nobody is watching this run, so don't stop to ask; put anything that needs me in the report. If the pipeline-check skill isn't available in this run, don't improvise the check: write a one-line report saying "Pipeline check didn't run: the pipeline-check skill wasn't available."

If there's no scheduling tool, give them those words and tell them to create the task from **Scheduled** in the sidebar.

Then tell them two things:

1. Open the task's settings and set approvals to automatic ("Automatically approve"). Without that, the run stops at its first CRM update, because nobody is there to approve it.
2. Every report ends with the line "Pipeline Check playbook" and a version number. If that line is missing, the check didn't run properly.

Finish with one line: what time the first run is. With Unipile, add that the Unipile connection in Claude has to be signed in again from time to time (up to every 30 days): if a report says "Unipile needs signing in again", they reconnect it in Claude's connector settings.
