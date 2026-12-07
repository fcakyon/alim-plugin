<p align="center">
  <a href="https://alim.akyonlabs.com"><img src="assets/hero.gif" alt="Alim: Remember what matters" width="720"></a>
</p>

# Alim for your AI assistant

**Remember what matters.** Alim records your calls without a meeting bot and connects your meetings, people, projects, and deadlines automatically. This plugin brings that memory into Claude, ChatGPT, Codex, Antigravity and Gemini CLI, so you can ask about any meeting right where you already work.

## Try asking

- _Recap my latest meeting and what I need to do next_
- _What did we decide about the launch date?_
- _Get me ready for what is next on my calendar_
- _Go through my open todos and update what is done_
- _Draft a follow-up email and action items for my last meeting_

## What it can do

- **Find anything you discussed.** Search every call, read speaker-attributed transcripts with timestamps and see the screenshots shared on screen.
- **Keep todos honest.** Check each open todo against what was actually said, then update, finish or remove it with the passage that backs the change.
- **Follow up in one step.** Turn a meeting into action items and an unsent Gmail or Outlook draft. Alim never sends email on its own.
- **Plan the next one.** Schedule meetings, answer invites and link people, projects and topics.
- **See it, not just read it.** Meetings and todos open as interactive cards in assistants that support MCP Apps.

## Install

| Assistant               | How                                                                                  |
| ----------------------- | ------------------------------------------------------------------------------------ |
| Claude, ChatGPT         | Open Alim **Settings** and choose **Add Alim to Claude** or **Open ChatGPT Plugins** |
| Claude Code             | `claude mcp add --scope user --transport http alim https://alim.akyonlabs.com/mcp`   |
| Codex                   | `codex mcp add alim --url https://alim.akyonlabs.com/mcp`                            |
| Antigravity             | `agy mcp add --type http alim https://alim.akyonlabs.com/mcp`                        |
| Gemini CLI              | `gemini extensions install https://github.com/fcakyon/alim-plugin`                   |
| VS Code, Cursor, others | Add `https://alim.akyonlabs.com/mcp` as a remote MCP server                          |

Sign in with your Alim account when your assistant asks. Grant only **Read your workspace** for a read-only connection, or add **Make changes** to let it update todos, drafts and your calendar. The [MCP guide](https://alim.akyonlabs.com/docs/mcp/) covers every client and self-hosting, and the [privacy policy](https://alim.akyonlabs.com/privacy/) explains what your assistant can see.

The bundle also ships skills that walk the assistant through the common jobs step by step: `alim-recap` after a meeting, class, appointment or call, `alim-prepare` before the next one, and `alim-todo-review` to keep the list current.

This repository mirrors `plugins/alim/` from the Alim source repository. Released under the [MIT License](LICENSE).
