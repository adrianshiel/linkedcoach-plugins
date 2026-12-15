# Pipeline Check

A daily check of your sales pipeline, run by Claude on a schedule. Each run:

1. Reads your CRM pipelines and open tasks.
2. Catches new leads from your quiz, booking tool, email, forms and LinkedIn, and adds anyone missing.
3. Reads every channel for every open lead before deciding anything: CRM notes, email, LinkedIn (including archived chats), email marketing, meeting notes, calendar and bookings.
4. Logs notes and tasks, moves stages only on clear evidence, and marks deals won when the money has arrived (payment tool or payment email) or lost when the person has said no in writing.
5. Makes sure every open deal has a task for its next action, so nobody drops out of sight.
6. Drafts up to 5 replies in your voice: email drafts in your inbox, and LinkedIn replies in the report if LinkedCoach has connected your LinkedIn. It never sends anything.
7. Reports back: who to follow up with today, what it changed, what needs your decision, and anything it couldn't check.

## Which CRMs it works with

| | CRMs |
| --- | --- |
| **Tested** | Less Annoying CRM (through the LinkedCoach connector included in this plugin), HubSpot (HubSpot's own connector, Free plan and above) |
| **Card written, writes not yet tested** | KitBoard (KitBoard's own connector). Reading is tested. |
| **Best effort** | Any other CRM with a Claude connector that can read and update your pipeline. Setup checks what its connector can do and switches off anything it can't. Clean-up is a report only. |
| **Won't work** | CRMs with no Claude connector |

## What you need

- A Claude Pro plan or above.
- Your CRM connected in Claude (see above).
- The apps you use for leads connected in Claude (for example Gmail, Google Calendar, Calendly, ScoreApp, Kit and your meeting-notes tool).
- A voice profile if you want drafts (the My Voice plugin builds one with you).
- LinkedIn is optional: LinkedCoach can connect your LinkedIn as part of working together. Without it, the check works on everything else and says LinkedIn wasn't checked.

## Set it up

1. Add the LinkedCoach marketplace, then install this plugin from **Browse plugins** (see the main README). Adding the marketplace on its own doesn't install the plugin. In Claude Code the same step is:

   ```
   /plugin install pipeline-check --marketplace adrianshiel/linkedcoach-plugins
   ```

2. Connect your CRM. **Less Annoying CRM:** open the plugin in **Customize, Plugins**, go to its **Connectors** tab and connect **less-annoying-crm**; on the sign-in page, paste your Less Annoying CRM API key (Settings, then Programmer API) and choose **Allow**. **HubSpot:** Customize, Connectors, Browse connectors, HubSpot, Connect. **Another CRM:** its connector from Browse connectors, or Add custom connector with the address from your CRM's help pages. If you don't use Less Annoying CRM, leave less-annoying-crm unconnected.
3. Start a new chat and say **"set up my pipeline check"**. Claude reads your CRM and apps, asks you to confirm the details, writes your settings document into your Google Drive, runs a test that changes nothing, and creates the scheduled task.
4. In the scheduled task's settings, set approvals to automatic. Without that the run stops at its first CRM update.

Every report ends with "Pipeline Check playbook" and a version number. If that line is missing, the check didn't run properly.

## Your data and your CRM

The check reads the apps you connect in Claude, using your own connections. It writes notes, tasks, new leads and stage changes (including won and lost, on clear evidence only, unless your settings say suggest only) to your CRM, and drafts to your email. It reads payment tools such as Stripe but never changes anything in them. It never sends a message, never deletes anything, and never changes your CRM's setup (pipelines, stages, fields). The one exception is Less Annoying CRM's three guarded clean-up tools, which only preview until you switch them on in your settings.

Always run the test that changes nothing first, and read a few reports before relying on it. The plugin is provided as is.

**Less Annoying CRM connector:** it runs at crm.linked.coach. Your CRM key is checked with Less Annoying CRM when you connect, then stored encrypted inside your own sign-in. It is only used to reach your own CRM, and is never shared with other clients. To cut access off at any time, delete the key in Less Annoying CRM.

**LinkedIn, when LinkedCoach connects it:** the check only reads LinkedIn. It never sends a message or a connection request.
