---
name: send-an-action
description: >
  Sends a form, an e-signature, a file request or an approval from Moxo to
  anyone, by name and email, and reads what came back: who opened it, what is
  done, the answers and the signed copy. Use when the user says 'get a
  signature', 'get this signed', 'send a form', 'collect files', 'get an
  approval', 'chase who hasn't done it', 'what came back', or 'did Maya sign'.
  Not for starting a flow from a template (use start-flow-for-client) and not
  for building one (use build-a-template). It shows Moxo's own summary of the
  send and sends only on a clear yes; reminders and cancels need a yes too.
---

# Send an action

An action is one request to one or more people: a form, an e-signature, a file
request, an approval, an acknowledgement, a to-do or a decision. The person gets
an email with a link and does it in their browser, without an account. The Moxo
server has a `send_an_action` prompt with the same routine; this skill adds the
first-run line and the follow-up.

## First run

Right after the user connects Moxo, if they have not asked for anything yet,
say one line and stop:

> Moxo is connected. Ask me to get a signature, send a form, collect files or get an approval from anyone, by name and email.

## 1. The person

- Call `list_users` with `search` set to the name or email the user gave.
- One clear match: use their `id`, and show the name and email so the user can
  catch a wrong match.
- Several matches: show up to three with email, and ask which one.
- No match: name them in the send itself, by name and email:
  `{ "name": "Maya Chen", "email": "maya@chenstudio.com" }` in
  `assigneeUserIds`. Moxo adds them when it sends. If the user gave no email,
  ask for it. Never invent or guess an email.

## 2. The type

| The user wants | Type |
| --- | --- |
| A document signed | e-signature |
| Files sent back (a W-9, statements, ID) | file request |
| Questions answered | form |
| A yes or no | approval |

Two or more in order (collect the W-9, then sign the letter) go in one
`send_action_plan`, 2 to 8 actions. One goes in `send_action`.

## 3. The document

An e-signature needs the PDF to sign.

- The user attached it: send the file with `add_action_file` and pass the id it
  returns as `documentFileId`.
- You can't pass the file (the app gives you no bytes): send without it. The
  summary carries an "Add the PDF" link; give it to the user, who adds the PDF
  in Moxo before the send goes out.

## 4. Show Moxo's summary

Call `send_action` (or `send_action_plan`). Nothing is sent yet. The answer is
the whole send, written by Moxo: who, with every email ("(new)" for someone not
yet in Moxo), what, the document, the due date, reminders and who it comes
from. Show it as it is, without rewording it, and ask one question: send it?

Only a clear yes counts: "yes", "send it", "go ahead". A question, a change, or
"looks good but…" is not a yes. If anything changes, call the send again with
the change and show the new summary.

## 5. Send on a yes

- The answer was `NEEDS_YES`: on a clear yes in the user's reply, call
  `confirm_proposal` with its `proposalId`. On a no, call `decline_proposal`.
  The result's first line says who got it, with a "See what Maya sees" link:
  show that line.
- The answer was `CONFIRM_IN_MOXO`: the send is confirmed in Moxo. Give the
  user the link in `error.details.openUrl` and stop. Don't call the send again.
- `QUOTA_EXCEEDED`: the month's sends are used up. Say the message as it is:
  it says whether the send was kept in the user's Drafts in Moxo.

## 6. What came back

When the user asks how it is going ("did Maya sign?", "what came back?"):

- `find_my_actions` lists the actions the user sent, each person with their
  status ("who hasn't signed?").
- `get_action` reads one: who opened it, who is done, the due date, and once
  it is done the answers and the files (the signed PDF and its certificate).
  Sensitive answers come masked (`ending 4821`); say them that way. File links
  expire after 10 minutes, so give them fresh, not from an earlier turn.

## 7. Chase or cancel, on a yes

- **Chase who hasn't done it:** `remind_actions` with the ids `find_my_actions`
  returned. Only the people who haven't answered are reminded. A reminder
  sends a real email, so name the people and the action and wait for a yes.
- **Cancel:** `cancel_action`. Say which action and that the people can no
  longer do it, and wait for a yes. A finished action can't be cancelled.

Both answer like the send: `NEEDS_YES` (confirm with `confirm_proposal` after
the yes) or `CONFIRM_IN_MOXO` (give the link).

A yes covers one change. Ask again before the next one.

## Example

```
User: Get Maya Chen at maya@chenstudio.com to sign the engagement letter by Friday.

Agent: (add_action_file with the attached PDF, then send_action)

Not sent yet. What it sends:
To: Maya Chen, maya@chenstudio.com (new)
E-signature "Engagement letter 2027"
Document: engagement-letter-2027.pdf
Due Fri, Jan 8
From: Lena Ortiz, Ortiz Bookkeeping

Send it?

User: Yes.

Agent: (confirm_proposal)
Sent to Maya Chen: E-signature "Engagement letter 2027", due Fri, Jan 8.
See what Maya sees: https://…
```
