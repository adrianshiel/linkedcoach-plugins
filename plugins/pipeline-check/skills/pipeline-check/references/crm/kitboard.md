# CRM card: KitBoard

Connector: **KitBoard**, KitBoard's own connector (a custom connector in Claude). KitBoard calls a contact a **Person**, a pipeline a **Board**, a deal a Person's place on a Board, and a task a **Nudge**. KitBoard sits on top of Kit (Kit.com), so check the **Kit tags** warning below before moving anyone.

## Tools this check may use

`list_boards`, `list_people`, `search_people`, `get_person`, `get_board_counts_v2`, `list_nudges`, `import_people` (one person at a time, for job 5 only), `place_person_on_board`, `add_note_v2`, `add_nudge`, `complete_nudge`, `update_person`, `preview_person_merge` (clean-up report only) and `search_help_docs`. Never call any other KitBoard tool. The others change boards, nudge rules, campaigns or assignees, import in bulk, undo imports, or write email drafts.

## Kit tags

A Board's Stages can be linked to Kit tags. When they are, moving someone into a Stage adds that Kit tag in the user's Kit account, and a Kit automation may start from it (an email sequence, for example). The settings say whether the user's Boards are linked. If they are, only make the stage moves the settings allow, and never move anyone backwards: KitBoard only syncs forwards.

## The nine jobs

1. **Boards and stages:** `list_boards`. Each Stage has an ID and a name; the settings say which Stages are won, lost or not qualified.
2. **Open deals:** `list_people` with `board_id` for each Board the settings cover (page with `next_cursor`). For each Person, `get_person` gives their Stage on each Board. Leave out anyone at a won or lost Stage. **Open tasks:** `list_nudges` (not done, soonest due first).
3. **Find a person:** `search_people` with their email, then their name. KitBoard can't search by LinkedIn URL: if the settings name a LinkedIn field, check it in `get_person` after a name match.
4. **History:** `get_person` gives Kit tags, Board Stages, recent notes and open Nudges. KitBoard's own email and meeting history is not the check's source for email: read email from the email app the settings switch on.
5. **Add a lead:** find the person first (job 3). If missing, `import_people` with one person: `email`, `first_name`, `last_name`, `source`, `board_id` and `stage_id` from the settings, `create_nudges` false, and the LinkedIn URL in `custom_fields` only under the field name in the settings. A Person needs an email: someone with no email can't be added, so list them under "Needs your decision". Then log a note (job 6).
6. **Log a note:** `add_note_v2` with `person_id`, `text`, and `interaction_type` (`email`, `meeting`, `text`, `other`).
7. **Tasks:** `add_nudge` with `person_id`, `title` and `due_at`. Complete with `complete_nudge`. Rescheduling a Nudge isn't available: say so under "Needs your decision" with the new date.
8. **Move a stage:** `place_person_on_board` with `person_id`, `board_id` and `stage_id`. Never pass `win`, `lost_reason` or a won or lost Stage, except a dated close the user already decided in a Nudge.
9. **Update a field:** `update_person` with only the fields that change. Use `custom_fields` only with field names the settings list: KitBoard creates any field name it doesn't know, so a typo becomes a new field. Never pass `kit_tags`, `add_kit_tags` or `remove_kit_tags`.

## Clean-up

Always a report. Look for People sharing a LinkedIn URL (from `get_person`), test entries (+aliases of the user's own email) and anyone placed twice on one Board. For a likely duplicate pair, `preview_person_merge` shows what a merge would keep: report it under "Needs your decision" for the user to merge in KitBoard (People, open the Person, Merge with another Person). Never merge on a name match alone.
