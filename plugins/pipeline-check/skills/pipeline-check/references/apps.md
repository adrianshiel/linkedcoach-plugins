# How to read each app

Use only the apps the settings switch on. Each section says what to look for and what never to do.

## Email (Gmail or Outlook)

- Search threads to or from each lead, including threads where they're only copied in.
- Meeting notes that arrive by email (for example Google Meet notes from gemini-notes@google.com) count as meeting notes: read them.
- New enquiries: replies to the user's offers, website enquiries, partner enquiries. Skip newsletters, notifications and suppliers.
- Payment emails: search for the providers the settings list (for example Stripe, PayPal, Payfunnels, Mercury) for anyone at a proposal stage.
- Drafts: check existing drafts before creating one, so there's never a second draft for the same person. If a draft contains a link that starts with a redirect (google.com/url, safelinks), say the link needs replacing.

## Calendar

Events with pipeline contacts in the last 3 days and next 2 days. Many calls are booked by direct invite rather than the booking tool, so always check the calendar too.

## Booking tool (Calendly, OnceHub or similar)

Bookings created in the last 3 days and calls in the next 2 days. List invitees to get names, emails and booking-form answers. The settings say which pipeline a booking goes to, often based on a booking-form answer. Some booking tools' connectors only show upcoming meetings, not when they were booked; then use the calendar and the booking confirmation emails to catch new bookings.

## Quiz tool (ScoreApp or similar)

Results from the quizzes the settings list, and only those. Most accounts also hold quizzes that belong to someone else; ignore them. The quiz tool's connector may not return the lead's country; if a browser is available, the lead's page in the app usually shows it.

## Email marketing (Kit or similar)

- Look each lead up by email. Note tags, location, what they've been sent, and whether they opened or clicked. Treat opens and clicks as signs of warmth, but an open within a few seconds of sending is an automatic scanner, not a person.
- Form sign-ups: for each form the settings list, check subscribers added in the last 3 days and place them as the settings say.
- Read what the settings say the email marketing already sends automatically. Never draft anything that repeats it (for example resending a quiz link the reminders already sent).

## Meeting notes (Wispr Flow, Fathom, Otter, Fireflies or similar)

Search by attendee email or name. A meeting that happened is evidence for a stage move if the settings have a rule for it.

The summary notes are written by the notetaker's AI and can be wrong: a price, a date or who agreed to what can come out differently from what was said. Use the summary to find your way around the call, but take every fact you record from the transcript: anything the user promised, any price, date or next step, any objection, and whether the lead said yes, no or not yet. If the transcript and the summary disagree, go with the transcript and say so in the CRM note ("summary said X; transcript says Y"). If there's no transcript, say in the note that it came from the summary only.

## LinkedIn through Unipile

Unipile holds each LinkedIn session on its own servers, so nothing depends on a browser tab. The settings give the user's own account (drafts allowed) and any team accounts to read (read only), each by name and Unipile account ID.

**Use only these Unipile tools:** `listAccounts`, `getInboxesList`, `getInboxChatsList`, `getChat`, `getMessagesList`, `getUserChat`, `getUserProfile`. Never call any other Unipile tool. Many of them send messages or invitations, react, follow, visit profiles or delete things on LinkedIn, and a pipeline check never does any of that.

**Start of the run.** Call `listAccounts` once. Each account the settings list must show status "running". If one doesn't, write under "Couldn't check": "[name]'s LinkedIn is [status] in Unipile and needs reconnecting." and treat that account as unread. If the Unipile tools refuse the call or ask for a sign-in, write: "Unipile needs signing in again." and treat LinkedIn as unread.

**Pace.** Unipile allows about one call a second. If a call is rate limited, the error says how long to wait: wait that long and try once more.

**What's new.** For each account, call `getInboxChatsList` with `after` set to the start of the look-back window (24 hours, or 72 on a Monday), `limit` 25 (LinkedIn refuses more), for these inboxes: `CLASSIC_PRIMARY`, `CLASSIC_ARCHIVED`, `SALES_NAVIGATOR_PRIMARY`, `SALES_NAVIGATOR_ARCHIVED`, plus any company page inboxes the settings list. Follow `next_cursor` until there isn't one. Each chat carries its `last_message`, with `is_sender` true when the account owner sent it. Skip group chats and chats with organisations (sponsored messages). Use this list to catch new people for step 2 and to spot pipeline leads with activity newer than their last CRM note.

**Finding a lead's chat**, in this order:

1. If the CRM contact has a "LinkedIn chat thread" field like `https://www.linkedin.com/messaging/thread/2-abc.../`, the chat ID is `CLASSIC_` followed by the part after /thread/ without the trailing slash. Call `getMessagesList` with it. If that comes back not found, go on to the next step.
2. If the contact has a LinkedIn URL, take the part after /in/ (without the trailing slash) and call `getUserProfile` with it as `user_id`. Its `id` (starts ACo) goes to `getUserChat`, which returns the chat IDs and inboxes. No chat means there has been no conversation on that account.
3. If a read-only sheet from the settings gives the person's LinkedIn ID (it starts ACo), pass it straight to `getUserChat`.
4. Otherwise, match by name against the chat lists from "What's new". A name match alone is enough to read the chat, but check the headline against what the CRM knows before logging anything.

When you find a classic chat and the contact's "LinkedIn chat thread" field is empty, save `https://www.linkedin.com/messaging/thread/[chat ID without CLASSIC_]/` to it with `crm_update_contact`, if the CRM has that field. If the LinkedIn URL is empty, save the `profile_url` from `getUserProfile` (the one with their name in it, not the ACo one).

**Reading a chat.** `getMessagesList` returns the newest messages first: 20 is enough to see the latest contact both ways; page back with `cursor` only if you need older history to draft. `is_sender` true means the account owner sent it. Messages with `is_event` true are LinkedIn system events, not real contact. Unipile reads LinkedIn live, so messages the user sent directly in LinkedIn are there; still read the chat again immediately before drafting, in case the user replied during the run.

**Profiles.** `getUserProfile` with `variant` `linkedin_classic` gives location, headline, profile URL and connection degree. Use it for the location check, for new people, and to confirm who someone is. According to Unipile's tool list, fetching a profile doesn't report a visit (only `visitUserProfile` does, which is never used), but keep it to the profiles you need: at most the number the settings allow (20 if not set). Never ask for extra profile sections: LinkedIn throttles them.

**Team accounts.** Read them the same way, never draft on them, and say in each CRM note whose account the conversation is on.

**Drafts.** LinkedIn has no draft folder through Unipile. Drafts go in the report and in a CRM task, as the skill's step 6 says. **Chat links.** For a classic chat, the link is `https://www.linkedin.com/messaging/thread/` + the chat ID without `CLASSIC_` + `/`, with every `=` in the ID written as `%3D`, for example `https://www.linkedin.com/messaging/thread/2-MDIy...XzEwMA%3D%3D/`. Write it out in full, starting with https://, as plain text on its own line: never only the ID, never shortened, never hidden behind link text. Writing `=` as `%3D` stops the link being cut off when it's clicked; LinkedIn opens both forms. For a Sales Navigator chat, give the person's full profile link instead and say the conversation is in the Sales Navigator inbox.

**Do not message.** Unipile has no labels. Use the **Never contact** list in the settings. An entry's LinkedIn URL may hold the person's ID (starts ACo) or their name, so compare it with both the chat's user ID and the profile URL before drafting for anyone.

## LinkedIn through Kondo

Kondo works only while the user has a normal browser tab of the Kondo web app open. If a call says no tab is connected, wait about a minute and try once more. If it still fails, write one line under "Couldn't check": "LinkedIn inbox wasn't reachable at HH:MM." Don't explain setup.

Kondo's stored messages are often empty, and then a search by name finds nobody even when the chat exists. Look chats up in this order:

1. If the CRM contact has a "LinkedIn chat thread" field, take the thread key from it (the part after /thread/, without the trailing slash) and call `read_chat` with the user's LinkedIn profile URN from the settings and that key.
2. Otherwise try `list_chats` by name (view everything), then by their LinkedIn profile URL. When you find the chat, save its thread URL to the contact's "LinkedIn chat thread" field with `crm_update_contact`, if the CRM has that field.
3. To see what's new without fetching every chat from LinkedIn, call `list_inbox` for "all", "archive" and "reminder" (limit 50 each) and compare each pipeline chat's latest activity with the latest contact already logged in the CRM. Many users archive a chat or set a reminder after every interaction, so pipeline chats are often there.
4. If `read_chat` comes back empty or with only one or two messages, and the chat has activity newer than the CRM's last note (or you need the history to draft), use `load_chat`, then `read_chat` again.
5. Messages the user sends directly in LinkedIn can be missing from Kondo until the chat is fetched. So before drafting for someone on LinkedIn, and before listing someone as waiting on the user's reply, run `load_chat` and `read_chat` again, even if the stored copy looks complete.

Also use `list_inbox` with an "after" time and the views for chats needing the user's reply and chats awaiting the other person's reply, to catch new people.

**Protect the user's LinkedIn account.** Some Kondo tools call LinkedIn directly, and too much of that can get the account restricted.

- Read from stored messages with `list_chats` (without `linkedin: true`), `list_inbox` and `read_chat`.
- Use `load_chat` only as above, and never more than the limit in the settings (5 if not set). Decide who gets the fetches before you make the first one, in this order: people waiting on the user's reply (warmest pipeline stage first), then pipeline people with new activity since the CRM's last note, then new people from step 2, and last anyone waiting on the other person's reply. If you need more, list the people you couldn't load under "Couldn't check" and don't draft for them on LinkedIn.
- Never use `list_connections`, `list_invites`, `set_invite_response`, `set_chat_archived`, or `list_chats` with `linkedin: true`.

**Drafts:** use `set_chat_draft`, only if the chat has no draft already (check the draft inbox). Kondo can't show the text of a saved draft: if a chat is in the draft inbox, don't draft for that person on any channel and say "there's an unsent draft in [name]'s LinkedIn chat that I couldn't read". If the person isn't a 1st-degree connection there's no chat to draft in: say so and suggest a connection request.

**Labels:** only if the settings define stage labels. Call `list_inboxes` once per run to get label keys by name; never hard-code them. Use `set_chat_label` with "add" or "remove", never "replace". Only label the chat of someone in the CRM pipeline, and only after reading that chat in this run. A chat carries at most one stage label: when the stage changes, remove the old one and add the new one. Never add or remove the labels the settings list as the user's own. If a label you need doesn't exist, don't create it; say so under "Needs your decision". List every label change under "Updated in the CRM".

## LinkedIn in a browser

Only if the settings switch it on and browser tools are available in the run. With Unipile, use the browser only for what a Unipile profile lookup couldn't give you. Use it to check a lead's profile, headline, location, recent activity and website. Read only: never send messages, connection requests, likes, comments or follows, and keep it to the profiles you need (about 20 a run at most). Work in a new tab and leave the user's tabs alone. If no browser is available, say so in one line under "Couldn't check".

## Documents (Google Drive or similar)

If the settings name a folder for prospect work: use a lead's folder link from the CRM if there is one, otherwise search the folder by name, and save the link back to the CRM when you find it. A proposal, mockup or report in the folder backs up the matching stage. A folder moved to the clients folder suggests they've become a client, but only suggest a win once the money has arrived.

## Read-only sheets

Some settings list a sheet the run should read but never change (for example an outreach tracker filled by an outreach task, or a log filled by another tool). Read it once per run, use it only as a pointer to people worth checking in their actual chat or inbox, and never act on the sheet alone.
