# MCP CalDAV Server

Universal MCP server for CalDAV protocol integration. Works with any CalDAV-compatible calendar server (Nextcloud, ownCloud, iCloud, Google, Yandex, etc.).

Supports two modes d'authentification :
- **Basic** : identifiant + mot de passe (ou app password)
- **Kerberos** : authentification SPNEGO via ticket Kerberos (pour les environnements d'entreprise AD/FreeIPA)

> See also: [QUICKSTART.md](QUICKSTART.md) | [CURSOR_SETUP.md](CURSOR_SETUP.md) | [PROVIDER_NOTES.md](PROVIDER_NOTES.md)

## Installation

### With pip

```bash
pip install -e .
```

### With uv

```bash
uv sync --dev
```

### Kerberos support (optional)

The `kerberos` extra adds `requests-kerberos` and its dependencies (~8 packages including `pyspnego`, `cryptography`, `gssapi`).

```bash
# System prerequisite (Debian/Ubuntu) :
sudo apt install libkrb5-dev

# Then install :
pip install -e ".[kerberos]"
# or
uv sync --extra kerberos
```

## Configuration

### Environment variables

| Variable | Required | Description |
|---|---|---|
| `CALDAV_URL` | Always | CalDAV server URL |
| `CALDAV_USERNAME` | Basic auth | Username |
| `CALDAV_PASSWORD` | Basic auth | Password or app password |
| `CALDAV_AUTH_TYPE` | No (default: `basic`) | `basic` or `kerberos` |

### Basic authentication (default)

```bash
export CALDAV_URL="https://caldav.example.com/"
export CALDAV_USERNAME="your-username"
export CALDAV_PASSWORD="your-password"
```

### Kerberos authentication

No password needed — uses your existing Kerberos ticket:

```bash
kinit your-username@YOUR.REALM   # obtain a ticket first
export CALDAV_URL="https://caldav.example.com/path/to/calendars/"
export CALDAV_AUTH_TYPE="kerberos"
```

### Common CalDAV server URLs

| Provider | URL | Notes |
|---|---|---|
| Nextcloud | `https://host/remote.php/dav/calendars/user/` | |
| ownCloud | `https://host/remote.php/dav/calendars/user/` | |
| Apple iCloud | `https://caldav.icloud.com/` | App-specific password |
| Google Calendar | `https://apidata.googleusercontent.com/caldav/v2` | App password required |
| Yandex Calendar | `https://caldav.yandex.ru/` | Aggressive rate limiting |
| FastMail | `https://caldav.fastmail.com/dav/calendars/user/` | |

## MCP Integration

This server works with any MCP-compatible client: **Claude Code**, **Claude Desktop**, **Cursor**, etc.

The configuration is a JSON file that tells the client how to start the server. It contains:
- `command` : absolute path to the `mcp-caldav` binary in your virtualenv
- `args` : CLI arguments (e.g. `--caldav-auth-type kerberos`)
- `env` : environment variables (URL, credentials)

### Claude Code

Create a `.mcp.json` file at the root of your project:

```json
{
  "mcpServers": {
    "mcp-caldav": {
      "command": "/absolute/path/to/.venv/bin/mcp-caldav",
      "env": {
        "CALDAV_URL": "https://caldav.example.com/",
        "CALDAV_USERNAME": "your-username",
        "CALDAV_PASSWORD": "your-password"
      }
    }
  }
}
```

Then restart Claude Code in the same directory. The MCP server will be loaded automatically.

For Kerberos auth, obtain a ticket first (`kinit`), then:

```json
{
  "mcpServers": {
    "mcp-caldav": {
      "command": "/absolute/path/to/.venv/bin/mcp-caldav",
      "args": ["--caldav-auth-type", "kerberos"],
      "env": {
        "CALDAV_URL": "https://caldav.example.com/path/to/calendars/"
      }
    }
  }
}
```

> **Note** : The Kerberos ticket must be valid before starting Claude Code. The `KRB5CCNAME` environment variable is inherited automatically.

### Claude Desktop

Add the same configuration block in `~/.claude/claude_desktop_config.json`.

### Cursor

1. Open Cursor Settings > Features > MCP Servers > + Add new global MCP server
2. Use the same JSON configuration as above.

See [CURSOR_SETUP.md](CURSOR_SETUP.md) for detailed instructions.

### CLI (standalone)

The server can also be run directly:

```bash
# Basic auth
mcp-caldav --caldav-url "https://..." \
           --caldav-username "user" \
           --caldav-password "pass"

# Kerberos auth
mcp-caldav --caldav-url "https://..." --caldav-auth-type kerberos

# With debug logging
mcp-caldav --caldav-url "https://..." -vv
```

## Available Tools

**Basic Operations:**

- `caldav_list_calendars` - List all available calendars
- `caldav_create_event` - Create a new calendar event (supports recurrence, categories, priority, attendees)
- `caldav_get_events` - Get events for a date range (returns extended fields: UID, categories, priority, attendees, recurrence)
- `caldav_get_today_events` - Get events for today
- `caldav_get_week_events` - Get events for the week

**Advanced Operations:**

- `caldav_get_event_by_uid` - Get a specific event by its UID
- `caldav_delete_event` - Delete an event by UID
- `caldav_search_events` - Search events by text, attendees, or location

**Features Supported:**

- Recurring events (RRULE) - Daily, Weekly, Monthly, Yearly patterns
- Categories/Tags - Organize events with categories
- Priority - Set priority levels (0-9, 0 = highest)
- Attendees with statuses - Track acceptance status (ACCEPTED/DECLINED/TENTATIVE/NEEDS-ACTION)
- Reminders - Multiple reminders per event

## Development

### Code Quality

This project uses several tools to ensure code quality:

- **mypy** - Static type checking with strict rules
- **ruff** - Fast linting and code formatting
- **pre-commit** - Automatic checks before commits

**Run quality checks:**

```bash
# Install dev dependencies
uv sync --group dev

# Run all checks
make check

# Or individually
make lint
make format
make type-check

# Or using pre-commit
make pre-commit-run
```

**Setup pre-commit hooks:**

```bash
uv run pre-commit install
```

See [CODE_QUALITY.md](CODE_QUALITY.md) for detailed information.

### Running Tests

**Unit tests (with mocks):**

```bash
make test
# or
make test-unit
```

**E2E tests (require real CalDAV server):**

```bash
# Create .env.e2e file with your credentials, then:
make test-e2e
```

**All tests:**

```bash
make test
```

**With coverage:**

```bash
make test-cov        # Terminal report
make coverage-html   # HTML report
```

See [tests/e2e/README.md](tests/e2e/README.md) for more details on e2e tests.

### Project Structure

```
caldav/
├── src/
│   └── mcp_caldav/
│       ├── __init__.py      # Main entry point
│       ├── server.py        # MCP server implementation
│       └── client.py         # CalDAV client wrapper
├── tests/
│   ├── test_server.py       # Server unit tests
│   ├── test_client.py       # Client unit tests
│   └── e2e/                 # End-to-end tests with real server
│       ├── test_client_e2e.py
│       └── conftest.py
├── pyproject.toml           # Project configuration
├── Makefile                 # Development commands
└── README.md                # This file
```

## License

See LICENSE file for details.
