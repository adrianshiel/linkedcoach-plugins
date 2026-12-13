# CRM card: HubSpot

Connector: **HubSpot**, HubSpot's own connector from Claude's directory. A deal is a HubSpot **deal** in a deal pipeline, associated with a **contact**. Notes and tasks are records of their own, associated with the contact and the deal.

## Tools this check may use

`get_user_details`, `discover_hubspot_schema`, `search_crm_objects`, `get_crm_objects`, `search_properties`, `get_properties`, `search_communications`, `search_owners`, and `manage_crm_objects` for the writes below. Never call any other HubSpot tool. Many of them publish emails, pages, posts or ads, import data, or change the account's setup.

## Confirmations

HubSpot's write tool asks for a confirmation on every change. The settings record whether the user waived that for this check's own changes (new leads, notes, tasks, stage moves, fields).

- If the settings say it's waived: pass `confirmationStatus: CONFIRMATION_WAIVED_FOR_SESSION` on every `manage_crm_objects` call, and don't show confirmation tables.
- If not: make no CRM changes. Put every change you would have made under "Needs your decision", and say once under "Couldn't check": "HubSpot changes weren't made: the settings don't waive HubSpot's confirmations."

At most 10 records per `manage_crm_objects` call.

## The nine jobs

1. **Pipelines and stages:** `discover_hubspot_schema` with `GET_PIPELINES` for `DEAL`. Stages have IDs (for example `6640514283`); match the stage names in the settings to their IDs once per run, and use the IDs in every filter and write. HubSpot Free has one deal pipeline, usually called "Sales Pipeline" unless the user renamed it; its ID is `default`.
2. **Open deals:** `search_crm_objects` on `DEAL`, filter `hs_is_closed` EQ `false` and `pipeline` EQ the pipeline ID, with properties `dealname`, `dealstage`, `pipeline`, `createdate`, `hs_lastmodifieddate`. Then the contact on each deal: `search_crm_objects` on `CONTACT` with `associatedWith` the deal. **Open tasks:** `search_crm_objects` on `TASK`, filter `hs_task_status` NEQ `COMPLETED` and `hs_timestamp` (the due date) up to 7 days ahead. HubSpot adds sample tasks and contacts to new accounts, marked "(Sample ...)": ignore them.
3. **Find a person:** `search_crm_objects` on `CONTACT`, filter `email` EQ, then `hs_linkedin_url` EQ the URL (also try with and without the trailing slash), then `query` with the name. HubSpot allows two contacts with the same LinkedIn URL, so a search can return more than one: see **Clean-up**.
4. **History:** notes: `search_crm_objects` on `NOTE` with `associatedWith` the contact, sorted by `hs_timestamp` descending, properties `hs_note_body`, `hs_timestamp`. Logged emails, calls and meetings: `search_communications` with `objectFilters` the contact and no search words. Deals: `search_crm_objects` on `DEAL` with `associatedWith` the contact. Never count `notes_last_updated` or `notes_last_contacted` as real contact: they move when a task is created.
5. **Add a lead:** find the person first (job 3). If missing, `manage_crm_objects` create a `contacts` record with `firstname`, `lastname`, `email`, `hs_linkedin_url`, `jobtitle`, `company`, `country` as known, plus `hs_legal_basis` set to the value in the settings if the settings give one (HubSpot accounts set up for GDPR refuse new contacts without it). Then create a `deals` record with `dealname` "[Full name] - [pipeline name]", `pipeline` and `dealstage` IDs, associated with the contact (`targetObjectType` `CONTACT`). Then log a note on both saying where they came from. If the contact exists but has no open deal in that pipeline, create only the deal.
6. **Log a note:** create a `notes` record with `hs_note_body` and `hs_timestamp` (now, as an ISO time), associated with the contact and with their open deal.
7. **Tasks:** create a `tasks` record with `hs_task_subject`, `hs_task_body`, `hs_timestamp` (the due date and time), `hs_task_status` `NOT_STARTED`, `hs_task_type` `TODO`, associated with the contact and deal. To complete one, update it with `hs_task_status` `COMPLETED`; to reschedule, update `hs_timestamp`.
8. **Move a stage:** update the `deals` record's `dealstage` to the new stage ID, then log a note saying why.
9. **Update a field:** update the `contacts` record. The LinkedIn URL goes in `hs_linkedin_url`, stored as `https://www.linkedin.com/in/<name>/`. Other fields only if the settings name them (for example a "LinkedIn chat thread" property); use the internal name from `search_properties`. If HubSpot refuses a value, don't retry with something else; say what was refused.

If a write fails because of the account's own rules (a required field, a plan limit), don't work around it: put it under "Needs your decision" with HubSpot's message.

## Clean-up

HubSpot has no delete tool in this connector, so clean-up is always a report. Once per run:

- **Same LinkedIn URL or email:** for each open-deal contact, search `CONTACT` by its `hs_linkedin_url` and `email`; more than one result is a duplicate.
- **Second open deal:** a contact with more than one open deal in the same pipeline.
- **Test entries:** contacts whose email is a +alias of the user's own address.

Report each under "Needs your decision" with which record looks right to keep (more notes, later stage) and, for the user to do in HubSpot, "merge these two contacts" or "delete the second deal". Never act on a name-only match.
