# Alim

Connect AI assistants to your Alim workspace over hosted MCP (`https://alim.akyonlabs.com/mcp`) with OAuth 2.1 + PKCE.

## Included

- **Hosted MCP server**: Search meetings, transcripts, summaries and screenshots, triage and update todos, save unsent Gmail or Outlook follow-up drafts, schedule meetings, and render interactive `meeting_show` and `tasks_show` MCP App views.
- **Bundled skills**:
  - `alim-todo-triage`: Checks open todos against recorded meeting evidence before updating or closing them.
  - `alim-meeting-followup`: Turns a recorded meeting into an unsent follow-up draft and action items.
- **OAuth scopes**: `alim:read` (**Read your workspace**) and `alim:write` (**Make changes**).

See [MCP documentation](https://alim.akyonlabs.com/docs/mcp/) and [Privacy policy](https://alim.akyonlabs.com/privacy/).

## Install

- **Gemini CLI**: `gemini extensions install https://github.com/fcakyon/alim-plugin`
- **Other clients**: add `https://alim.akyonlabs.com/mcp` as a remote MCP server. The [MCP documentation](https://alim.akyonlabs.com/docs/mcp/) has the exact steps for Claude, ChatGPT, Codex, Antigravity, VS Code and Cursor.

This repository mirrors `plugins/alim/` from the Alim source repository. Released under the [MIT License](LICENSE).
