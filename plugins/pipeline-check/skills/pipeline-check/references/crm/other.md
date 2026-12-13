# CRM card: any other CRM

For a CRM without its own card, setup wrote a **tool map** into the settings: for each of the nine jobs, the connector's tool that does it, how to call it, and any field names. That map is this card. Its CRM runs in best-effort mode.

## Rules

- Use only the tools in the tool map. Never call any other tool on that connector, even if it looks useful.
- A job the map marks "not available" is skipped. Put what you would have done under "Needs your decision" (for example "Log a note on Sam: this CRM's connector can't add notes"), and carry on.
- Never call a tool that deletes, archives, merges, imports, sends (email, SMS, messages), publishes, charges or changes the CRM's setup, whatever the map says. If the map lists one, skip it and say so under "Couldn't check".
- If the connector asks for a confirmation on writes, follow the settings: if they say the user waived it for this check's own changes, pass the waiver the tool offers; if not, make no CRM changes and list them under "Needs your decision".
- If a tool's answer doesn't match what the map expects (missing fields, a different shape, an error twice), stop using that tool for the rest of the run and say so under "Couldn't check": "[CRM]: [job] didn't work this run ([what happened])."
- Never count the CRM's own "last activity" or "last updated" date as real contact.

## Clean-up

Always a report, never a change: people sharing an email or LinkedIn URL, test entries (+aliases of the user's own email) and second open deals for the same person in one pipeline, each under "Needs your decision" with which record looks right to keep.
