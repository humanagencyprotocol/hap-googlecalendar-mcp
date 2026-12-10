# @humanagencyp/google-calendar-mcp

Google Calendar MCP server for the [Human Agency Protocol](https://humanagencyprotocol.com).

Exposes Google Calendar v3 operations as MCP tools. Designed for use inside [Suveren's gateway](https://github.com/suverenai/suveren-gateway), which gates each tool against an active `calendar` mandate (newest profile: `calendar@0.7`) and supplies the OAuth credentials from its encrypted vault.

## Tools

| Tool | Category | Description |
|---|---|---|
| `list_calendars` | read | List the user's calendars |
| `list_events` | read | List events (with time window + search) |
| `get_event` | read | Fetch a single event |
| `free_busy` | read | Query free/busy across calendars |
| `create_event` | write | Create a new event |
| `update_event` | write | Patch an existing event |
| `delete_event` | destructive | Delete an event (cannot be undone) |

## Authentication

Reads three environment variables and exchanges the refresh token for a short-lived access token itself (refreshed before it expires):

| Variable | Purpose |
|---|---|
| `GOOGLE_CLIENT_ID` | OAuth2 client ID |
| `GOOGLE_CLIENT_SECRET` | OAuth2 client secret |
| `GOOGLE_CALENDAR_REFRESH_TOKEN` | OAuth2 refresh token |

Inside Suveren's gateway, the gateway supplies all three from its vault after the user completes the OAuth flow in the UI.

## Standalone use (outside Suveren's gateway)

```bash
GOOGLE_CLIENT_ID="..." GOOGLE_CLIENT_SECRET="..." GOOGLE_CALENDAR_REFRESH_TOKEN="..." npx @humanagencyp/google-calendar-mcp
```

Obtain a refresh token via any Google OAuth2 flow with offline access and the scope `https://www.googleapis.com/auth/calendar` (or the narrower `calendar.events` + `calendar.readonly` pair).

## License

MIT — see [LICENSE](LICENSE).
