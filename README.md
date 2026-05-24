# teams-cli

A minimal command-line interface for managing teams via the Teams API.

## Prerequisites

- Python 3.12+
- `pip install -r requirements.txt`

## Usage

```
teams-cli [--url URL] <command>
```

### Global options

| Option | Default | Description |
|--------|---------|-------------|
| `--url URL` | `http://teams-api.127.0.0.1.sslip.io` | API base URL |
| `--version` | | Show version and exit |

### Commands

| Command | Description |
|---------|-------------|
| `health` | Check API health and team count |
| `list` | List all teams |
| `get <team-id>` | Get a specific team by ID |
| `create <name>` | Create a new team |
| `delete <team-id>` | Delete a team |

### Examples

```bash
# Check API connectivity
python teams_cli.py health

# Create a team
python teams_cli.py create "Backend Team"

# List all teams
python teams_cli.py list

# Get a specific team
python teams_cli.py get "123e4567-e89b-12d3-a456-426614174000"

# Delete a team
python teams_cli.py delete "123e4567-e89b-12d3-a456-426614174000"

# Use a different API endpoint
python teams_cli.py --url http://teams-api.staging.example.com list
```

## Installation

```bash
pip install -r requirements.txt
chmod +x teams_cli.py

# Optional: make available globally
ln -s $(pwd)/teams_cli.py ~/.local/bin/teams-cli
```

## Exit codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Error (connection failure, HTTP error, unexpected exception) |
