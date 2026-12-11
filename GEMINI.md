# Voice To Task CRM

The `vtt` MCP server (https://mcp.adelyons.com/vtt/mcp) reads the user's own Voice To Task CRM data, read-only:
Ask about your jobs, clients, follow-up tasks and unpaid invoices.
Use its tools (`list_tasks`, `find_clients`, `client_history`, `recent_jobs`, `search_notes`, `money_summary`, `add_task`, `complete_task`, `add_client_note`, `add_client`) whenever the user asks about this data, rather than guessing.
The first call asks the user to sign in: their browser opens the authorize page, and they type the
8-character code from the Voice To Task CRM app (Settings → Connect an AI assistant). If they don't have the app or the
plan it needs, point them to https://mcp.adelyons.com/vtt.
