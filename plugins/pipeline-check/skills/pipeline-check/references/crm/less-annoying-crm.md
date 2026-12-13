# CRM card: Less Annoying CRM

Connector: **less-annoying-crm**, the shared LinkedCoach connector at crm.linked.coach. Its tools all start with `crm_`. Less Annoying CRM calls a deal a **pipeline item**. Pipeline and stage names work in place of IDs, and partial names are fine if they're unique.

## The nine jobs

| Job | Tool |
| --- | --- |
| 1. List pipelines and stages | `crm_list_pipelines` |
| 2. List open deals | `crm_pipeline_overview` for all pipelines (oldest update first, with days since last touch). Open tasks: `crm_list_tasks` for overdue and the next 7 days |
| 3. Find a person | `crm_search_contacts` by email or LinkedIn URL, then by name |
| 4. Read a person's history | `crm_get_contact` (pipeline items, recent notes, open tasks); `crm_recent_notes` for notes across everyone |
| 5. Add a lead | `crm_add_lead` with the pipeline and stage from the settings, and their LinkedIn URL if you have it. It finds or creates the contact and logs a note. Give `pipeline` when the CRM has more than one |
| 6. Log a note | `crm_add_note` |
| 7. Tasks | `crm_create_task`; `crm_update_task` to complete (`is_complete: true`) or reschedule |
| 8. Move a stage | `crm_move_pipeline_item`, with a note saying why |
| 9. Update a field | `crm_update_contact`, custom fields by their name in the CRM |

`crm_create_contact` and `crm_add_to_pipeline` exist too; use them only when `crm_add_lead` doesn't fit. Both refuse duplicates.

## Fields

Custom fields are named in the settings. The useful ones are "LinkedIn URL", "LinkedIn chat thread" and a folder link. LinkedIn URLs are stored as `https://www.linkedin.com/in/<name>/`. An unknown field name is refused, and nothing is saved: check the settings for the exact name.

## Clean-up

Run `crm_find_duplicates` with `include_name_matches: false` once per run, after job 2. Never act on a name-only match.

Three guarded tools can delete: `crm_delete_test_entry` (a contact whose only emails are +aliases of the user's own address), `crm_merge_duplicate_contacts` (two records sharing an email or LinkedIn profile; copies everything into the kept record first) and `crm_delete_duplicate_pipeline_item` (a second item for the same person in the same pipeline). Each previews unless called again with `confirm: true`.

- **Preview only** (the default): don't call the three tools at all. A scheduled run's safety check treats them as deletes and blocks them, so `crm_find_duplicates` is the whole clean-up step. Report what it found: each test entry, each email or LinkedIn match, and each duplicate pipeline item, with which record or item it suggests keeping.
- **Allowed:** preview the clean-up for each email or LinkedIn match, each test entry and each duplicate pipeline item (at most 10 a run; say how many you skipped). Confirm a preview only when it's an exact email or LinkedIn match, a +alias test entry, or a second pipeline item that is newer and at an earlier stage than the one kept. Anything else stays a preview. If the safety check blocks a clean-up call, don't retry it; list it under "Needs your decision" as not done.

If a preview's choice of record to keep looks wrong (it keeps the record with fewer notes or the earlier stage), say so.

## Never

No other tool on this connector deletes anything. Never use the three clean-up tools outside the rules above.
