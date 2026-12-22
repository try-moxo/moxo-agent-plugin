# Changelog

All notable changes to this plugin will be documented here.

## 1.8.0

- New skill, `send-an-action`: send a form, an e-signature, a file request or an approval to anyone, by name and email. It finds the person or names someone new, picks the type, attaches the PDF with `add_action_file` (or gives you the "Add the PDF" link), shows Moxo's own summary of the send, and sends only on your yes with `confirm_proposal`. Later it reads what came back with `get_action` (who opened it, the answers with sensitive ones masked, the signed copy and its certificate), and reminds or cancels on your yes. After you connect, it says one line on what you can ask.
- The description, keywords and Codex card lead with actions: "Send forms, e-signatures, file requests and approvals, track flows, and build workflows in Moxo." Codex gets the prompt "Get a signature on this PDF from a client".
- `morning-triage` skips the counts line when `get_dashboard_summary` isn't in the tool list, as with browser sign-in.
- `start-flow-for-client` no longer calls `add_user`, which browser sign-in doesn't get: someone new goes into the start by email and is added when the flow starts. It names the start's fields as the tool does (`roleAssignments` as a list, `customFields`).
- README: a **Send actions** section, the new skill, and the tool table cut to what each sign-in gets.
- README: sign in with your browser wherever you can. A token is only for setups with no browser, and there are two kinds: a connection token from Settings → My Conductor → Other AI apps (drafts, and asks before a live change) and a personal access token from Settings → Personal access tokens on plans with the REST API (writes directly).

## 1.7.0

- The skills and this README name today's tools (`get_build_context`, `query_steps` with waitingOnMe, `get_flow` views, `start_flow` with mode "test", `list_users`, `add_user`); the old names they used answered "renamed" and cost a turn.
- One Moxo address for AI apps. Signed in from the browser, Moxo waits for your yes before a live change. Reads and drafts run at once. A live change (publish, a template's notifications, complete a step, a reminder, a pause) answers `NEEDS_YES` with a `proposalId`: after your yes in the chat the skill calls `confirm_proposal`, or `decline_proposal` on a no. A start (a test run that sends included), a meeting with other people, a change to who does the work, who may start or own a template and how it starts, and ending or skipping work answer `CONFIRM_IN_MOXO` with a link that opens it in Moxo, filled in, for one click.
- `start-flow-for-client` ends with that link: "Ready to start: open this link to check and start it in Moxo." It opens the Start flow dialog with the template, the people and the start fields already filled in.
- `build-a-template` and `morning-triage` confirm their live changes with `confirm_proposal` after your yes. `templates-in-git` is unchanged: the Moxo command line still publishes directly.

## 1.6.0

- Region: US (the default), EU, Australia or Singapore. In Claude Code it is the plugin's **Region** setting, asked for when the plugin is enabled, and it picks the server address (`api.moxo.com`, `api.eu.moxo.com`, `api.au.moxo.com` or `api.sg.moxo.com`, each with `/mcp-server`). It needs Claude Code 2.1.271 or later. Cursor and Codex stay on the US address; the README gives the lines for the other regions.
- Browser sign-in is the default: pick your organization in Moxo and click Approve. In Claude Code and Cursor the plugin's server always signs in with your browser, so the **Moxo API token** field is gone: an app sends a token whenever the field exists, even an empty one, and then can't offer browser sign-in. In Codex the token stays optional (`MOXO_API_TOKEN`); without it, `codex mcp login moxo` signs in with your browser.
- If you used the token field: after updating, sign in with your browser once. To keep using a token, put it in your environment as `MOXO_API_TOKEN` and add Moxo by hand, as the README shows for each app.
- README: a **Connect** section with the two ways to sign in, the region addresses, and notes for Codex outside the US and for Claude and Claude Desktop (a custom connector at the region's address). Personal access tokens are under **Settings → Personal access tokens**.
- `templates-in-git` signs in outside the US with `moxo login --region eu` (or `au`, `sg`), and CI sets `MOXO_HOST` for those regions.

## 1.5.0

- New skill, `templates-in-git`: keeps Moxo templates as YAML files in a repository with the Moxo command line (`@moxo/cli`). It pulls a template, shows what an edit changes before saving it, pushes it to the draft, tests and publishes on your yes, and sets up CI that checks template changes in pull requests and saves them on merge. A push from a file someone else has changed since is refused; the skill pulls again rather than overwrite their work.
- README: a **Templates in your repository** section.

## 1.4.0

- build-a-template sends `draftRevision` as `baseVersion`; `version` is the published version number.

- `manage_template_versions`: list a template's published versions and restore an earlier one into the draft (running flows keep their version).

- The internal-user tools use product words: `list_internal_users`, `get_internal_user`, `invite_internal_user` (were `list_team_members`, `get_team_member`, `invite_team_member`).

- Two new skills for building workflows. `design-a-process` talks a process through in plain words (who is involved, the steps, decisions, deadlines, what happens when something is late or rejected, and which systems it touches), maps it onto what Moxo can do, and shows a short design to approve. `build-a-template` builds or changes the template as a draft in small, checked steps, gives you a link and a test run, and publishes only on your yes.
- `start-flow-for-client` points to the new skills for building templates, and to a test run when you only want to try a template.
- README: a **Build workflows** section, and the new learn, build and template setup tools.
- Build with a personal access token (as you) or an org API key (like an admin). A test run needs a personal access token.
- README lists every tool the server offers, including `act_on_step`, `add_step`, `manage_flow`, `post_flow_message`, `upload_step_file`, `step_files`, `get_flow_history` and `get_report`.

## 1.3.0

- Codex: install the plugin with `codex plugin marketplace add try-moxo/moxo-agent-plugin`, then `codex plugin add moxo@moxo`. It brings the Moxo server and the three skills, and reads the token from the `MOXO_API_TOKEN` environment variable. New files: `.agents/plugins/marketplace.json`, `.codex-plugin/plugin.json` and `.codex-mcp.json`.
- Removed the root `plugin.json` and `mcp.json` (the Agent Plugins package). When a root `plugin.json` is present, Codex takes the server from the root `mcp.json` and ignores the one in `.codex-plugin/plugin.json`, and the root file can't carry a token. The root package couldn't sign in anywhere for the same reason: the standard has no way to supply a token. Cursor and Claude Code don't read these files and are unchanged.

## 1.2.0

- The plugin connects straight to Moxo's hosted server at `https://api.moxo.com/mcp-server` over HTTP again, with the token sent as `Authorization: Bearer <token>`. Moxo's servers now answer a connection on any server, so the problem that 1.0.1 worked around is gone. Node.js is no longer needed, and the plugin works in cloud agents.
- Cursor: the server is configured in `.cursor-plugin/plugin.json`, the same way 1.0.0 did it. Set the token as before in **Dashboard → Plugins → Configure**.
- Claude Code: `.mcp.json` sends the `moxo_api_token` option as the header. Nothing changes for people who already set it.
- Agent Plugins: `mcp.json` names the server and carries no token, as the standard requires. Add the header in your client's MCP settings.
- `@moxo/mcp-server` still works for clients that can only run local programs.

## 1.1.0

- The repository is now `try-moxo/moxo-agent-plugin` (was `moxo-cursor-plugin`), since it serves more than Cursor. GitHub redirects the old address.
- Claude Code support: `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` and `.mcp.json`. Install with `/plugin marketplace add try-moxo/moxo-agent-plugin`, then `/plugin install moxo@moxo`. Claude Code asks for the Moxo API token when the plugin is enabled and keeps it out of `settings.json` (in the macOS Keychain, or Claude Code's credentials file elsewhere).
- Agent Plugins 1.0.0 support: a root `plugin.json`, and `mcp.json` now declares the Agent Plugins schema. Cursor reads the same `mcp.json` as before.
- Three skills: `morning-triage`, `start-flow-for-client` and `flow-status-report`. Cursor and Claude Code load them from `skills/`.
- Same server as 1.0.1: `npx -y @moxo/mcp-server@1`.

## 1.0.1

- The plugin now runs Moxo's `@moxo/mcp-server` package locally with `npx` (pinned to major version 1) instead of connecting to `https://api.moxo.com/mcp-server` directly. Connecting directly failed in production because Moxo's servers keep each MCP session on one server, and Cursor's HTTP client does not send back the cookie that routes it there; the package does.
- Requires Node.js 20 or newer.

## 1.0.0 — initial release

- Added the `moxo` MCP server pointing at `https://api.moxo.com/mcp-server`.
- Auth uses a Moxo personal access token supplied by the user as a request header.
- Logo: Moxo's app icon.
