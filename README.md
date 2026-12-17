# BriefMe

BriefMe turns a meeting plan into a shared countdown timer. Describe the meeting, and Claude
builds a timed agenda in BriefMe where every topic gets its own timebox. Use it for standups,
retros, workshops or any meeting that has to finish on time. Later, ask for changes in plain
language, and only the topics you mention change.

## Getting started

The setup guide for every Claude app is at https://briefme.us/docs/mcp.

## Use it

- "Make a 15-minute standup agenda for my team"
- "Plan a 60-minute sprint planning meeting with a demo, estimation and a wrap-up"
- "Build a 45-minute retro agenda: what went well, what didn't, action items"

Claude replies with two links. The share link (`share_url`) is a read-only live timer that stays
in sync on every screen. It is safe for a calendar invite. The edit link (`edit_url`) is the
private control page where you start, pause and advance the meeting. Keep it with the organizer.

## What the plugin contains

Three skills (`create-agenda`, `edit-agenda`, `delete-agenda`), which are instructions only, and
one connector URL, `https://briefme.us/mcp/claude`. There are no scripts, hooks, binaries or local
servers.

## What the connector's tools can do

The BriefMe server at `https://briefme.us/mcp/claude` brings the tools below. They act only on
BriefMe agendas: one whose edit link the conversation holds or, once you connect an account, one
saved to that account.

- **Publish:** `create_agenda` creates an agenda and publishes it at a share link. Anyone who has
  the link can open the agenda and its live timer. The link is not listed or indexed anywhere.
- **Change:** `update_agenda` renames an agenda. `add_block`, `update_block`, `reorder_blocks` and
  `remove_block` add, edit, reorder and delete its topics.
- **Delete:** `delete_agenda` deletes an agenda and its timer history permanently. Its share link
  and edit link stop working at once, and it cannot be recovered. The `delete-agenda` skill has
  Claude ask you to confirm first.
- **Change access:** `rotate_edit_token` replaces the edit link: the old one stops working at once
  for everyone who had it. `release_agenda` takes a saved agenda out of your account for good. Its
  share link keeps working for 7 more days, then the agenda expires.
- **Read only:** `get_agenda`, `get_shared_agenda` (the public agenda behind a share link someone
  sent you) and `list_agendas` (your account's agendas) change nothing.
- **Send and pay:** none of the tools sends email, messages or invitations, posts to another
  service, or takes or makes a payment.

## Data

Claude sends BriefMe, at `https://briefme.us/mcp/claude`, the meeting and topic titles, durations
and descriptions you ask for, and the codes in the agenda's share and edit links. If you connect
a BriefMe account, requests also carry proof of that sign-in. Like any website, BriefMe sees standard
request details such as the network address.

Agendas created without an account expire after 7 days. Saved agendas do not expire. BriefMe
calls no language model of its own. Beyond the processors named in the privacy policy, it
shares your data with no one.

## Accounts

An account is optional. Creating and running agendas needs none. On Claude on the web, the
desktop app and Cowork, when you ask for something that needs your account, such as your saved
agendas, Claude shows a Connect button. Select it to sign in to BriefMe with Google or
Microsoft. In Claude Code, Claude tells you how to sign in. You can also sign in on briefme.us
to save agendas.

## Links

- Website: https://briefme.us
- Setup: https://briefme.us/docs/mcp
- Privacy: https://briefme.us/privacy
- Terms: https://briefme.us/terms
- Support: https://briefme.us/support
