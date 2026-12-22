# Almost Jacked for Hevy

[![CI](https://github.com/almostjacked/hevy-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/almostjacked/hevy-mcp/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/%40almostjacked%2Fhevy-mcp)](https://www.npmjs.com/package/@almostjacked/hevy-mcp)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-io.github.almostjacked%2Fhevy--mcp-blue)](https://registry.modelcontextprotocol.io/v0/servers?search=almostjacked)
[![Install in Cursor](https://img.shields.io/badge/Cursor-Install_MCP-black)](https://cursor.com/install-mcp?name=hevy&config=eyJ0eXBlIjogImh0dHAiLCAidXJsIjogImh0dHBzOi8vaGV2eS1tY3AuYWxtb3N0amFja2VkLmNvbS9tY3AifQ%3D%3D)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_MCP-0098FF)](https://insiders.vscode.dev/redirect/mcp/install?name=hevy&config=%7B%22type%22%3A%20%22http%22%2C%20%22url%22%3A%20%22https%3A%2F%2Fhevy-mcp.almostjacked.com%2Fmcp%22%7D)

Unofficial MCP server for [Hevy](https://hevy.com), by [Almost Jacked](https://github.com/almostjacked)
(npm: `@almostjacked/hevy-mcp`). Design training programs in
chat; your AI creates the routines directly in your Hevy account and analyzes
your logged training. The hosted connector uses **Sign in with Hevy** (OAuth);
the local/self-host options use a Hevy PRO API key (hevy.com/settings?developer).

## Use it

### Hosted (easiest — claude.ai web, mobile, desktop)
Add a custom connector in claude.ai → Settings → Connectors (name it
"Almost Jacked for Hevy"):

    https://hevy-mcp.almostjacked.com/mcp

Click Connect and **Sign in with Hevy** — no API key needed. Prefer a key?
Expand "Use a Hevy API key instead" on the same page (Hevy PRO).

### Claude Desktop one-click
Download [`hevy-mcp.mcpb`](https://github.com/almostjacked/hevy-mcp/releases),
double-click, paste your key when prompted.

### Local (Claude Code / Cursor / any stdio client)
    claude mcp add hevy -e HEVY_API_KEY=<key> -- npx -y @almostjacked/hevy-mcp

### Self-host (free, your own infra)

The published package ships the worker — no clone needed:

```bash
mkdir hevy-worker && cd hevy-worker && npm init -y
npm install @almostjacked/hevy-mcp wrangler
cat > wrangler.jsonc <<'EOF'
{
  "name": "hevy-mcp",
  "main": "node_modules/@almostjacked/hevy-mcp/dist/worker.js",
  "compatibility_date": "2026-07-01",
  "compatibility_flags": ["nodejs_compat"]
}
EOF
npx wrangler deploy
npx wrangler secret put AUTH_TOKEN     # any long random string — becomes your Bearer token
npx wrangler secret put HEVY_API_KEY   # from hevy.com/settings?developer
```

Add your worker URL (`https://hevy-mcp.<your-subdomain>.workers.dev/mcp`) to clients
that support custom headers — e.g. Claude Code:
`claude mcp add --transport http hevy-selfhost <url> --header "Authorization: Bearer <token>"`.
claude.ai custom connectors don't support custom auth headers; for claude.ai use the
hosted instance above, or front your worker with Cloudflare Access.

## Tools

| Tool | Description |
|------|-------------|
| search_exercises | Search the user's Hevy exercise library by name (fuzzy). Returns template id, exact title, type, muscle group and equipment. |
| list_routine_folders | List the user's routine folders (id + title). Check this before creating a folder — reuse an existing one when the name matches. |
| create_routine_folder | Create a routine folder, or return the existing folder if one with this exact title already exists (never duplicates). |
| list_routines | List the user's existing routines (id, title, folder_id, exercise_count). Use to avoid creating duplicates. |
| create_routine | create a routine (lb-first: weight_lb snaps to 2.5/5 lb increments; RPE folded into notes; supersets; duration/distance targets supported) |
| get_workouts | Get the user's most recent logged workouts, newest first, as compact summaries: title, date, duration, and per-exercise set count + top set. Use get_workout for full set-by-set detail of one workout. |
| get_workout | Get one logged workout with every set (weights in kg). Use the id from get_workouts. |
| get_workout_count | Total number of workouts the user has ever logged in Hevy. |
| get_exercise_history | past sets + estimated 1RM in lb for one exercise (full history, optional date range) |
| get_routine | Get one routine in full (all exercises and sets). Always call this before update_routine so you can send back the complete routine. |
| update_routine | Replace an existing routine. WARNING: this overwrites the routine — Hevy replaces its exercises with exactly what you send, so first call get_routine and include every exercise you want to keep. Folder cannot be changed here; duration/distance/custom-metric set targets round-trip safely. |
| get_training_summary | weekly sessions/volume (lb), sets per muscle group, top-lift 1RM trend |

## Privacy Policy
Your Hevy API key and training data pass through only to api.hevyapp.com.
The stdio/.mcpb versions run entirely on your machine. The hosted instance
stores your encrypted OAuth grant and, if you used Sign in with Hevy, your
Hevy access/refresh tokens (in Cloudflare Durable Object storage, encrypted at
rest). Disconnecting revokes the grant; to cut off Hevy access entirely, also
remove the app from your Hevy account.

The hosted instance also logs:

- **Sign-ins:** your user ID (your Hevy user ID, or a hash of your API key) and,
  if you used Sign in with Hevy, your Hevy username.
- **Tool usage:** user ID, tool name, success or failure, client app, sign-in
  method and duration. Kept for 3 months.
- **Blocked or rate-limited requests:** user ID or IP address.

It does not log tool arguments or your training data. Logs are stored with
Cloudflare, the hosting provider, and are not shared with anyone else. The
stdio/.mcpb versions send no usage data.
