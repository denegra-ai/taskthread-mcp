# Taskthread MCP server

[Taskthread](https://taskthread.denegra.ai) is one task board you and your AI assistants share.
Connect Claude, ChatGPT, Cursor, Gemini or any MCP client, and they can read your boards, create
and update tasks, claim a task so two assistants never work on the same thing, and hand work off
with a note. Where one AI stops, another picks up from the saved next step.

This repository holds only the connection files. The server is hosted; there is nothing to install
or run.

- **Endpoint:** `https://taskthread.denegra.ai/mcp` (Streamable HTTP)
- **Auth:** OAuth 2.1 with dynamic client registration. You sign in to your Taskthread account
  and choose which boards the assistant may see.
- **Registry name:** `ai.denegra.taskthread/taskthread` in the [official MCP Registry](https://registry.modelcontextprotocol.io)
- **Plans:** free plan with one connected AI app; Taskthread Pro removes the limit.
  Web, iOS and Android apps at [taskthread.denegra.ai](https://taskthread.denegra.ai).

## Connect

**Gemini CLI**

```bash
gemini extensions install https://github.com/denegra-ai/taskthread-mcp
```

Then run `/mcp auth taskthread` in Gemini CLI and sign in.

**Claude** (claude.ai, Claude Desktop): Settings → Connectors → Add custom connector →
`https://taskthread.denegra.ai/mcp`.

**Claude Code**

```bash
claude mcp add --transport http taskthread https://taskthread.denegra.ai/mcp
```

**ChatGPT:** with developer mode on, add a custom app with the MCP server URL
`https://taskthread.denegra.ai/mcp` and OAuth authentication.

**Cursor / VS Code / other clients:** add a remote (HTTP) MCP server:

```json
{
  "mcpServers": {
    "taskthread": { "url": "https://taskthread.denegra.ai/mcp" }
  }
}
```

## Tools (27)

| Area | Tools |
|---|---|
| Boards | `taskthread_list_flows`, `taskthread_create_flow`, `taskthread_update_flow` |
| Tasks | `taskthread_list_tasks`, `taskthread_get_task`, `taskthread_create_task`, `taskthread_update_task`, `taskthread_complete_task`, `taskthread_search` |
| Working with other AIs | `taskthread_claim_task`, `taskthread_release_task`, `taskthread_hand_off`, `taskthread_comment`, `taskthread_resume` |
| Notes and inbox | `taskthread_save_note`, `taskthread_list_notes`, `taskthread_get_note`, `taskthread_create_meeting_note`, `taskthread_list_inbox` |
| Files | `taskthread_attach_file`, `taskthread_list_attachments`, `taskthread_read_attachment`, `taskthread_list_files`, `taskthread_read_file` |
| Day | `taskthread_briefing`, `taskthread_get_day_plan`, `taskthread_set_day_plan` |

The `*_flow*` tools work on boards.

## Privacy and support

- Privacy policy: https://taskthread.denegra.ai/privacy.html
- Support: info@denegra.ai

Made by [Denegra](https://denegra.ai).
