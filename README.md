# Voice To Task CRM: Gemini CLI extension

Ask about your jobs, clients, follow-up tasks and unpaid invoices.

Ask Gemini CLI about your own [Voice To Task CRM](https://mcp.adelyons.com/vtt) data. Read-only: it can't change anything in
the app. By [Adelyons](https://adelyons.com/).

## Install

```bash
gemini extensions install https://github.com/adelyons-mcp/voice-to-task-crm
```

## Connect

1. In the Voice To Task CRM app, open **Settings → Connect an AI assistant** and tap Connect. You get an 8-character
   code that works once, for ten minutes.
2. In Gemini CLI, run `/mcp auth vtt`. Your browser opens the authorize page; type the code.
3. Ask in plain words. Tools: `list_tasks`, `find_clients`, `client_history`, `recent_jobs`, `search_notes`, `money_summary`, `add_task`, `complete_task`, `add_client_note`, `add_client`.

Disconnect any time from the same screen in the app. Some apps include this with their paid plan
or Pro; the app's Connect screen says so.

## Other assistants

The same server works in Claude, ChatGPT, the Gemini app and any MCP client: `https://mcp.adelyons.com/vtt/mcp`.
Step-by-step setup: https://mcp.adelyons.com/vtt#setup

## Privacy

Read-only access to your own data, only while a connection exists. The server keeps counts and
timings only, never your questions or the answers. Privacy policy: https://adelyons.com/privacy.html
· Support: dev@adelyons.com
