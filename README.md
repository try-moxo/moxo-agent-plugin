# Moxo

Plugin that connects AI agents in Cursor, Claude Code and Codex to [Moxo](https://moxo.com) through Moxo's hosted [Model Context Protocol](https://modelcontextprotocol.io/) server. Nothing runs on your machine.

Moxo is a workflow platform for business processes that run across teams and clients. With this plugin an agent can send a form, an e-signature, a file request or an approval to anyone, by name and email, and tell you what came back. It can also see which flows need attention, read where a flow stands, start a flow from a template, complete steps, and send reminders, all in the signed-in user's Moxo organization, and help you design a new process and build it as a Moxo template. Seven skills turn the most common requests into a repeatable routine, and one of them keeps templates as files in your repository with the Moxo command line.

## Connect

You choose two things, once: your region, and how you sign in.

**Region.** US (most organizations), EU, Australia or Singapore. Each region has its own address, and an app connects to one region only. Not sure? Ask your Moxo admin.

| Region | Server address |
| --- | --- |
| US | `https://api.moxo.com/mcp-server` |
| EU | `https://api.eu.moxo.com/mcp-server` |
| Australia | `https://api.au.moxo.com/mcp-server` |
| Singapore | `https://api.sg.moxo.com/mcp-server` |

**Sign in with your browser.** Use this wherever you can. The first time the app connects, it opens a Moxo page. Pick your organization and click **Approve**. Nothing to copy or paste.

**A token, only where there's no browser:** CI, scripts, a remote machine. Two kinds, both made in Moxo and both acting as you:

- **A connection token** (`mxo_cmcp_…`), from **Settings → My Conductor → Other AI apps → Use a token instead**. It works like signing in: the agent reads and drafts, and changes live work only after you say yes.
- **A personal access token** (`mxo_pat_…`), from **Settings → Personal access tokens**, on plans with the REST API. It writes directly, with exactly your access.

A token works only in your organization's region. Keep it in an environment variable named `MOXO_API_TOKEN`, never on a command line or in a chat: add the line `export MOXO_API_TOKEN="<your token>"` to your shell profile (for example `~/.zshrc`) in an editor, then open a new terminal. In CI, save it as a secret.

## Install in Claude Code

Add this repository as a plugin marketplace, then install the plugin from it:

```
/plugin marketplace add try-moxo/moxo-agent-plugin
/plugin install moxo@moxo
```

From a terminal, the same steps are `claude plugin marketplace add try-moxo/moxo-agent-plugin` and `claude plugin install moxo@moxo`.

When the plugin is enabled, Claude Code asks for your **Region** (US unless you pick another). Then sign in with your browser: run `/mcp`, choose `moxo` and sign in. To change the region later, run `/plugin configure moxo@moxo`. The Region setting needs Claude Code 2.1.271 or later.

To use a token instead, set `MOXO_API_TOKEN` (see **Connect**) and add Moxo yourself, with your region's address. The single quotes keep `${MOXO_API_TOKEN}` as a name; Claude Code reads the token from your environment each time it connects.

```bash
claude mcp add-json --scope user moxo '{"type":"http","url":"https://api.moxo.com/mcp-server","headers":{"Authorization":"Bearer ${MOXO_API_TOKEN}"}}'
```

Then turn off the plugin's own Moxo server in `/mcp`, so only one connects.

## Install in Cursor

1. Open **Cursor Settings → Plugins**.
2. Search for **Moxo**.
3. Click **Install**.

Or run `/add-plugin moxo` in chat. Sign in with your browser when Cursor asks.

The plugin connects to the US. Outside the US, or to use a token, add Moxo yourself in `~/.cursor/mcp.json` with your region's address, then turn off the plugin's `moxo` server in **Cursor Settings → MCP**:

```json
{
  "mcpServers": {
    "moxo-eu": {
      "url": "https://api.eu.moxo.com/mcp-server"
    }
  }
}
```

For a token, set `MOXO_API_TOKEN` (see **Connect**) and add `"headers": { "Authorization": "Bearer ${env:MOXO_API_TOKEN}" }` to that entry.

## Install in Codex

1. Add this repository as a plugin marketplace, then install the plugin from it:

   ```bash
   codex plugin marketplace add try-moxo/moxo-agent-plugin
   codex plugin add moxo@moxo
   ```

2. Outside the US, point the server at your region: add these lines to `~/.codex/config.toml`, with your region's address.

   ```toml
   [mcp_servers.moxo]
   url = "https://api.eu.moxo.com/mcp-server"
   ```

3. Sign in with your browser: `codex mcp login moxo`.

To use a token instead, set `MOXO_API_TOKEN` (see **Connect**) and start Codex from a new terminal. Outside the US, also add `bearer_token_env_var = "MOXO_API_TOKEN"` under `[mcp_servers.moxo]`. `codex mcp list` then shows `MOXO_API_TOKEN` under **Bearer Token Env Var**.

The plugin brings the Moxo server and the skills. If you added Moxo by hand with `codex mcp add moxo` before, remove that first with `codex mcp remove moxo`. If you added this marketplace before version 1.3.0, run `codex plugin marketplace upgrade moxo` before `codex plugin add`.

## Claude and Claude Desktop

Add a custom connector with your region's address (for example `https://api.eu.moxo.com/mcp-server`), then sign in with your browser.

## Other clients

Add your region's address to your client's MCP settings, over Streamable HTTP. A client that supports MCP sign-in opens your browser. Otherwise it sends a token as the header `Authorization: Bearer <token>`, read from the client's secure settings or an environment variable.

If your client can't send a header, run Moxo's npm package [`@moxo/mcp-server`](https://www.npmjs.com/package/@moxo/mcp-server) instead (see **Notes**). The skills in `skills/` follow the [Agent Skills](https://agentskills.io) format, so a client that supports it can load them from this repository.

## Skills

| Skill | Use it for |
| --- | --- |
| `send-an-action` | "Get Maya Chen to sign this engagement letter by Friday." Finds the person or names someone new by name and email, picks the type, attaches the PDF, shows Moxo's summary of the send and sends only on your yes. Later it says who opened it, what is done, the answers and the signed copy, and reminds or cancels on your yes. |
| `morning-triage` | "What needs me in Moxo?" Lists the steps waiting on you and the overdue flows, picks the one thing to do first, and offers reminders. |
| `start-flow-for-client` | "Start onboarding for Acme." Finds the person and the right template, fills every role and start field, and starts the flow only after you say yes to a summary. |
| `flow-status-report` | "How are the Acme flows doing this month?" A report for one client or one template over a date range: what started, finished, is stuck, and what happened. |
| `design-a-process` | "Help me set up vendor onboarding." Talks the process through in your words first (who, steps, decisions, deadlines, what happens when something is late or rejected), then shows how Moxo would run it and builds only after you say yes. |
| `build-a-template` | "Add a finance approval to the invoice template." Builds or changes a template as a draft, checks it, gives you a link and a test run, and publishes only when you say so. |
| `templates-in-git` | "Put our Moxo templates in this repo." Pulls templates into YAML files with the Moxo command line (`@moxo/cli`), shows what an edit changes before saving it, pushes it to the draft, and sets up CI that checks template changes in pull requests and saves them on merge. |

`send-an-action`, `morning-triage`, `start-flow-for-client` and `flow-status-report` build on the server's prompts (`/send_an_action`, `/show_my_attention`, `/start_flow_for`, `/flow_activity_summary`), which you can still run on their own.

## Send actions

Ask for what you need in your own words. You can ask things like:

- "Get a signature on this PDF from a client."
- "Send Ravi Patel at ravi@patelco.com a W-9 file request and the engagement details form, due next Friday."
- "Who hasn't signed yet? Chase them."
- "What came back from Maya?"

The person gets an email with a link and does it in their browser, without an account. Someone not yet in Moxo is added when the send goes out. Before anything is sent, Moxo writes the whole send (who, with every email, what, the document, the due date and who it comes from) and the agent shows it to you as it is. Your own action goes out when you say yes in the chat; the agent then shows who got it, with a link to see it as they will. A send into a shared conversation or with a payment opens in Moxo for you to confirm there.

When it is done, the agent reads the answers and the files back to you: the signed PDF and its certificate as links that last 10 minutes, and sensitive answers masked (`ending 4821`). Reminders and cancels ask for your yes too.

No Moxo account yet? In the US, the browser sign-in page lets you create your organization and come straight back to your chat.

## Build workflows

Describe a process and the agent builds it in Moxo with you. You can ask things like:

- "Help me design a client onboarding workflow."
- "Build an invoice approval: the requester submits, a manager approves, and anything over $10,000 also goes to finance."
- "Add a deadline to the vendor review step, then let me try it."

On a plan with the REST API, signed in as you with your browser or either kind of token, the agent builds as you: only what you could build in Moxo yourself, with the action types on your organization's plan. An org API key builds like an admin. A test run needs you signed in as yourself, not an org API key. Without the REST API, signing in brings Conductor and running your flows, but not template building.

Every change to a template goes to a draft, never straight to live work. The agent checks the draft after each change and fixes what it can, then gives you a link to open it in Moxo and offers a test run: you get the emails, marked [TEST], and the run stays out of live work and reports. It publishes only when you say yes.

The agent never asks for passwords, keys or tokens. When something needs a person in Moxo, such as connecting an app or adding a secret, it tells you what to do and gives you the link.

## Templates in your repository

The `templates-in-git` skill runs the Moxo command line, [`@moxo/cli`](https://www.npmjs.com/package/@moxo/cli) (Node.js 20 or later), for teams that keep templates next to their code:

```
npx @moxo/cli login                       # sign in in the browser
npx @moxo/cli login --region eu           # outside the US: eu, au or sg
npx @moxo/cli templates pull tpl_123      # the draft as a YAML file
npx @moxo/cli templates plan <file>       # what an edit changes; nothing saved
npx @moxo/cli templates push <file>       # save it to the draft
```

A push changes only the draft, and it is refused if someone changed the template since you pulled, so nobody's work is overwritten. In CI, the command line uses the personal access token of whoever owns the pipeline, saved as a secret named `MOXO_TOKEN`. Outside the US, CI also sets `MOXO_HOST` to the region's address, for example `api.eu.moxo.com`. Guide: https://developers.moxo.com/docs/guides/moxo-cli

## MCP

Every client connects to your region's server (see **Connect**) over Streamable HTTP. With browser sign-in, the client signs in through Moxo's sign-in page. With a token, it sends `Authorization: Bearer <token>`. Each client reads its own configuration:

| Client | Configuration | Region | Token, if you use one |
| --- | --- | --- | --- |
| Claude Code | `.mcp.json` (via `.claude-plugin/plugin.json`) | The plugin's **Region** option builds the address | `MOXO_API_TOKEN`, in a server you add with `claude mcp add-json` |
| Cursor | `mcpServers` in `.cursor-plugin/plugin.json` | US; other regions in `~/.cursor/mcp.json` | `MOXO_API_TOKEN`, in a server you add in `~/.cursor/mcp.json` |
| Codex | `.codex-mcp.json` (via `.codex-plugin/plugin.json`) | US; other regions in `~/.codex/config.toml` | The `MOXO_API_TOKEN` environment variable |
| Other clients | Your client's MCP settings | Your region's address | Your client's MCP settings |

The tool catalogue lives on Moxo's servers, so new tools appear without updating the plugin. Because the connection is plain HTTPS, it also works in cloud agents that can't run local programs.

## What the agent can do as you

Browser sign-in and both kinds of token act as you, in one organization. The agent can see and do what you can in Moxo, nothing more: someone who isn't an admin sees only their own flows and can't invite internal users. Signed in with your browser or a connection token, it drafts and asks before it changes live work; with a personal access token it writes directly. Disconnect an app or a connection token at any time in **Settings → My Conductor → Other AI apps**, and revoke a personal access token in **Settings → Personal access tokens**; the plugin stops working at once.

Write tools (`send_action`, `start_flow`, `complete_step` and the rest below) change real work, and the build tools change and publish templates, so keep your client's tool approval on if you want to confirm each one.

## What agents can do

Signed in with your browser or a connection token, the tools follow what your organization works with:

| Category | Tools | Who gets them |
| --- | --- | --- |
| Send actions | `send_action`, `send_action_plan`, `add_action_file`, `get_action`, `find_my_actions`, `remind_actions`, `cancel_action` | Everyone |
| Your work and the yes | `what_needs_me`, `confirm_proposal`, `decline_proposal`, `ask_conductor`, `get_conductor_turn` | Everyone |
| Find and learn | `search`, `get_me`, `list_users`, `search_moxo_docs` | Everyone |
| Read flows | `list_flows`, `get_flow` (views "summary", "steps", "step", "messages", "history", "files"), `query_steps` | Organizations that run flows |
| Run flows | `start_flow`, `complete_step`, `act_on_step` (remind, reassign, skip and more), `add_step`, `edit_step`, `manage_flow` (pause, archive and more), `post_flow_message` | Organizations that run flows |
| Build templates | `get_build_context`, `list_templates`, `get_template`, `change_template`, `check_template`, `publish_template`, `manage_template_settings` | Organizations that run flows, on a plan with the REST API |
| Everything else in the API | `moxo_api_search`, `moxo_api_read`, `moxo_api_write` | Plans with the REST API |

A personal access token gets the developer list instead: the reads and writes above plus the rest of the REST API (reports, the audit trail, adding people, uploads, cancelling a flow, agents, triggers and data tables), through its own tools or the catalog.

The server also offers prompts (`/send_an_action`, `/show_my_attention`, `/flow_activity_summary`, `/start_flow_for`) and resources for flows and your attention queue. The hosted server is the source of truth for tool names and schemas; new tools appear without reinstalling the plugin.

## Notes

- **Self-hosted Moxo:** change the server URL to `https://<your-moxo-host>/mcp-server` after install.
- **No header support:** a client that can only start local programs can run [`@moxo/mcp-server`](https://www.npmjs.com/package/@moxo/mcp-server) instead: `npx -y @moxo/mcp-server@1` with `MOXO_API_TOKEN` set to your token. It needs Node.js 20 or newer.
- **Org API keys** (`mxo_sk_…`) also work as the token, but they act for the whole organization rather than a person, so tools that act as a person (`complete_step`, declining or reviewing with `act_on_step`, `post_flow_message`, `add_user` (kind "internal"), your attention queue, test runs, and agent, trigger and template settings) don't work with them, and neither does the `morning-triage` skill. Building templates works with an org key; it builds like an admin. An org key reaches only the tools its scopes allow. Use a personal access token unless you are setting up shared automation.
- Requests are limited to 600 per minute per token.

## Docs

- Moxo MCP server: https://developers.moxo.com/docs/mcp
- npm package: https://www.npmjs.com/package/@moxo/mcp-server
- Moxo command line: https://www.npmjs.com/package/@moxo/cli
- Moxo REST API: https://developers.moxo.com/docs
- Server addresses: see **Connect**

Logo is Moxo's app icon.

## License

Apache-2.0
