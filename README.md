# qontinui-web-mcp

MCP (Model Context Protocol) server for the Qontinui web platform (`qontinui-web`). It lets AI assistants manage the platform's projects, workflows, states, transitions, variables and executions through the Qontinui API.

Qontinui is a **software factory**: AI agents develop software autonomously and in parallel against a digital twin of the software-development process, governed by served policy, gates and evidence. `qontinui-web` is the factory's web platform, and this server is the agent-facing door to its project and configuration API. The workflow and state configurations it manages are the model-based GUI-automation format that Qontinui started from; the [`qontinui`](https://github.com/qontinui/qontinui) library is the only repo that still does GUI automation itself.

## Features

- **Project Management**: Create, read, update, delete projects
- **Workflow Development**: Build and modify workflows
- **State and Transition Management**: Define states (with identifying images), transitions and variables
- **Configuration Import/Export**: Full configuration management
- **Capture Sessions**: Record user actions and learn workflows from them
- **Execution Control**: Trigger and monitor automation runs

## Installation

```bash
cd qontinui-web-mcp
poetry install
```

## Configuration

Set environment variables for the Qontinui API:

```bash
# Development (local)
export QONTINUI_API_URL="http://localhost:8000"

# Production
export QONTINUI_API_URL="https://api.qontinui.io"

# Authentication (obtain from Qontinui web app)
export QONTINUI_ACCESS_TOKEN="your-jwt-token"
# OR use credentials
export QONTINUI_EMAIL="your-email@example.com"
export QONTINUI_PASSWORD="your-password"
```

## Usage

### With Claude Desktop

Add to your Claude Desktop configuration (`~/.claude/claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "qontinui-web": {
      "command": "poetry",
      "args": ["run", "qontinui-web-mcp"],
      "cwd": "/path/to/qontinui-web-mcp",
      "env": {
        "QONTINUI_API_URL": "http://localhost:8000",
        "QONTINUI_EMAIL": "your-email@example.com",
        "QONTINUI_PASSWORD": "your-password"
      }
    }
  }
}
```

### With Claude Code

Add to your project's `.mcp.json`:

```json
{
  "mcpServers": {
    "qontinui-web": {
      "command": "poetry",
      "args": ["run", "qontinui-web-mcp"],
      "cwd": "/path/to/qontinui-web-mcp",
      "env": {
        "QONTINUI_API_URL": "http://localhost:8000"
      }
    }
  }
}
```

## Available Tools

### Authentication
- `auth_login` - Authenticate with email/password
- `auth_status` - Check current authentication status
- `auth_logout` - Clear stored credentials

### Projects
- `list_projects` - List all accessible projects
- `create_project` - Create a new project
- `get_project` - Get project details
- `update_project` - Update project metadata/configuration
- `delete_project` - Delete a project

### Configuration
- `export_configuration` - Export project configuration as JSON
- `import_configuration` - Import configuration into project
- `validate_configuration` - Validate configuration without importing

### Workflows
- `create_workflow` - Add workflow to project
- `update_workflow` - Modify existing workflow
- `delete_workflow` - Remove workflow from project
- `list_workflows` - List workflows in project

### States
- `create_state` - Define UI state with identifying images
- `update_state` - Modify state definition
- `delete_state` - Remove state from project
- `list_states` - List states in project

### Images
- `add_image` - Add pattern image to project
- `list_images` - List images in project
- `delete_image` - Remove image from project

### Transitions, variables and capture sessions
- `create_transition`, `update_transition`, `delete_transition`, `list_transitions`
- `create_variable`, `get_variable`, `update_variable`, `delete_variable`, `list_variables`, `get_variable_history`
- `create_capture_session`, `add_capture_action`, `upload_capture_screenshot`, `complete_capture_session`, `get_capture_session`, `list_capture_sessions`
- `generate_workflow_from_capture`, `list_learned_workflows`, `approve_learned_workflow`

### Execution
- `execute_workflow` - Run workflow on connected runner
- `get_execution_status` - Check execution progress
- `cancel_execution` - Stop running workflow

## Development

```bash
# Install dependencies
poetry install

# Run tests
poetry run pytest

# Format code
poetry run ruff format src/

# Lint (includes import sorting via the `I` rule)
poetry run ruff check src/

# Type check
poetry run mypy src/
```

## API Endpoints

This MCP server communicates with the Qontinui backend API:

| Environment | URL |
|-------------|-----|
| Development | `http://localhost:8000` |
| Production | `https://api.qontinui.io` |

## License

Licensed under the GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later). See [LICENSE](LICENSE) for full terms.
