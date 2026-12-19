---
name: templates-in-git
description: >
  Keeps Moxo templates as files in a code repository and changes them with the
  Moxo CLI: pull a template to a YAML file, edit it, plan the change, push it to
  the draft, test and publish, and set up CI that plans on pull requests and
  pushes on merge. Use when the user says 'put our Moxo templates in this repo',
  'track the vendor onboarding template in git', 'review template changes in
  pull requests', 'push this template file to Moxo', or 'set up CI for our Moxo
  templates'. Not for building a template by chatting (use build-a-template),
  not for working out a process (use design-a-process), and not for starting or
  checking flows (use start-flow-for-client, morning-triage or
  flow-status-report). Never pushes without a plan first, never overwrites
  someone else's change, and never publishes without a yes.
---

# Templates in git

A Moxo template can live as a YAML file next to the code that depends on it.
The Moxo CLI (`@moxo/cli`, command `moxo`) moves it between the file and Moxo.
The file names steps, roles and fields by keys people write, never by internal
ids, so it reads well in a pull request.

Changes made this way follow the same checks as the builder: a push only ever
changes the draft, and the published version keeps running until someone
publishes.

## 1. Get the CLI and sign in

Run `npx @moxo/cli --version`. If the user wants it installed, run
`npm install -g @moxo/cli`; otherwise use `npx @moxo/cli` in place of `moxo`
below.

Run `moxo whoami`. If nobody is signed in, run `moxo login`. It opens Moxo's
sign-in page in the browser and shows a code to confirm there. The person picks
the organization and approves the CLI; the token goes to the system keychain.
Never ask for, accept or paste a password, key or token. If the user pastes a
token into the chat, don't use or repeat it: suggest they revoke it in Moxo
under Settings › Personal access tokens.

If `moxo login` says this Moxo doesn't offer browser sign-in yet, the person
signs in with a token themselves: they create a personal access token in Moxo
(Settings › Personal access tokens), save it to a file, and run
`moxo login --token < token.txt` in their own terminal, then delete the file.
Tell them the steps; never handle the token yourself.

Each region of Moxo signs in its own organizations: US (the default), EU,
Australia and Singapore. If the organization is outside the US, or the sign-in
page says it is in another region, sign in there with `--region`, for example
`moxo login --region eu` (`us`, `eu`, `au` or `sg`).

Each sign-in reaches one organization. To work in another one, sign in again
with `moxo login --profile <name>` and pass `--profile <name>` on each command.

## 2. Pull a template into the repo

1. Find it: `moxo templates list --search <words>`. If several match, ask which.
2. Pull it: `moxo templates pull <template id> -o templates/<name>.yaml`.
   Nothing changes in Moxo.
3. Suggest committing the file, so later changes show up as a diff.

To bring a template in from another organization or a teammate, use
`moxo templates export <id> -o <file>` and `moxo templates import <file>`.

## 3. Edit, then plan

Edit the YAML file. Use the keys already in it; a new step, role or field needs
its own new key. When you need what a step type takes, ask the MCP server
(`get_build_context` with view "action_types") or run `moxo help --json`.

Always run `moxo templates plan <file>` before a push. It compares the file with
the template in Moxo, runs every check, lists the changes and saves nothing
(`moxo templates diff` is the same command). Fix each issue it reports, then
plan again. Show the user the list of changes in plain words.

## 4. Push to the draft

Run `moxo templates push <file>` only after a clean plan and the user's yes. It
saves the changes to the draft; nothing reaches people until someone publishes.

If the push is refused because the template changed since the file was pulled,
someone else edited it. Never use `--overwrite` to get past this unless the user
says to throw away the other change. Instead:

1. Pull again into the same file, so git shows both changes.
2. Make the user's change again on top of the new version.
3. Plan, then push.

Tell the user whose change came in, if the CLI names them.

## 5. Test and publish

- `moxo templates test <id>` starts a test run of the draft. The user holds
  every role and gets the emails, marked [TEST]. Ask first.
- `moxo templates publish <id>` makes the draft the version every new flow
  uses, under the user's name. Run a plan first and publish only on a clear
  yes. Running flows keep the version they started with.

## 6. Set up CI

When the team wants template changes reviewed in pull requests:

- On a pull request: `moxo templates plan templates/ --json`, and post the
  result as a comment.
- On merge to the main branch: `moxo templates push templates/`.
- The token: the owner of the pipeline creates a personal access token in Moxo
  (Settings › Personal access tokens) and adds it as a CI secret named
  `MOXO_TOKEN`. The CLI reads it from that variable. CI acts as that person,
  with their permissions. Let the user add the secret themselves; never handle
  its value. Outside the US, also set `MOXO_HOST` to the region's address, for
  example `api.eu.moxo.com`.

Publishing stays a person's step unless the team asks for it in CI.

## Everything else

Every other part of Moxo's API is reachable from the CLI too: `moxo search
<words>` finds a command, and `moxo api <METHOD> <path>` calls any endpoint.
Commands that email or message people ask before they run; scripts pass
`--yes`. Add `--json` for output a script can read.

## When it fails

- **Exit code 1:** the command was refused: a failed check, a missing
  confirmation (scripts pass `--yes`), or a mistake in the command. Read the
  message and follow it.
- **Exit code 2:** the template changed since the file was pulled. Pull again
  and redo the change, as in step 4.
- **Exit code 3:** not signed in, or the sign-in expired. Run `moxo login`
  again.
- **No permission:** the CLI acts as the signed-in person. If their role can't
  build, publish or use personal access tokens in that organization, the CLI
  can't either. An admin can change that under Settings › Permission groups.
