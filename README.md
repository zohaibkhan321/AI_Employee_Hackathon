# Personal AI Employee

> Your autonomous "Digital FTE" - a self-managing AI agent that handles personal and professional tasks around the clock, powered by Claude Code for execution and Obsidian for centralized management.

## What is This?

Personal AI Employee is an intelligent automation system designed to function as your digital full-time employee. It continuously:

- **Observes** your communications, appointments, and incoming data (Perception Layer)
- **Processes** information and generates strategic action plans (Intelligence Layer)
- **Implements** authorized tasks such as correspondence and scheduling (Execution Layer)

Complete oversight maintained through an approval-based Human-in-the-Loop system.

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   PERCEPTION    │────▶│   INTELLIGENCE  │────▶│    EXECUTION    │
│  (Data Watchers)│     │  (Claude Code)  │     │  (MCP Servers)  │
│                 │     │                 │     │                 │
│ - Email Mon.    │     │ - Vault Analysis│     │ - Email Sending │
│ - Calendar Sync │     │ - Plan Creation │     │ - Social Posts  │
│ - Social Feed   │     │ - Task Priority │     │ - Transactions  │
└─────────────────┘     └─────────────────┘     └─────────────────┘
        │                       │                       │
        ▼                       ▼                       ▼
   /vault/Inbox          /vault/Plans           /vault/Done
   /vault/Needs_Action   /vault/Pending_Approval
                         /vault/Approved
```

## Getting Started

### System Requirements

- Python 3.13 or higher
- [uv](https://docs.astral.sh/uv/) package manager
- [Obsidian](https://obsidian.md/) (vault interface)
- Claude Code CLI

### Setup Instructions

1. **Navigate to project directory:**
   ```bash
   cd AI_Employee_Hackathon
   ```

2. **Install project dependencies:**
   ```bash
   uv sync
   ```

3. **Initialize environment configuration:**
   ```bash
   cp config/.env.example .env
   ```

4. **Configure authentication in `.env`:**
   - Configure Gmail API access (instructions in [Gmail Configuration](#gmail-configuration))
   - Ensure `DEV_MODE=true` for safe testing!

5. **Launch Obsidian workspace:**
   - Start Obsidian
   - Select "Open folder as vault"
   - Choose `./vault` directory

6. **Personalize AI behavior:**
   - Modify `vault/Company_Handbook.md` to set your preferences
   - Update `vault/Business_Goals.md` with your priorities

### Gmail Configuration

1. Navigate to [Google Cloud Console](https://console.cloud.google.com/)
2. Initialize a new project or choose an existing one
3. Activate the Gmail API service
4. Generate OAuth 2.0 credentials (Desktop app type)
5. Download credential file and place as `config/credentials.json`
6. Transfer Client ID and Secret to `.env` configuration

## Directory Organization

```
AI_Employee_Hackathon/
├── .claude/                # Claude Code settings
├── .specify/               # Spec-Kit Plus configurations
├── skills/                 # Modular AI capabilities (SKILL.md)
├── backend/
│   ├── watchers/           # Input monitoring systems
│   ├── mcp_servers/        # Task execution modules
│   ├── orchestrator/       # Central coordination engine
│   └── utils/              # Common utilities
├── vault/                  # Obsidian workspace (control center)
│   ├── Dashboard.md        # Overview interface
│   ├── Company_Handbook.md # Configuration & guidelines
│   ├── Business_Goals.md   # Strategic objectives
│   ├── Inbox/              # Incoming data stream
│   ├── Needs_Action/       # Processing queue
│   ├── Plans/              # Generated strategies
│   ├── Pending_Approval/   # Review queue
│   ├── Approved/           # Execution queue
│   ├── Rejected/           # Declined tasks
│   ├── Done/               # Completed activities
│   ├── Logs/               # Activity records
│   ├── Briefings/          # Executive summaries
│   └── Accounting/         # Transaction history
├── config/
│   ├── .env.example        # Configuration template
│   ├── mcp.json            # MCP server settings
│   └── rate_limits.json    # Throttling configuration
├── scripts/                # Helper utilities
├── docs/                   # Project documentation
└── tests/                  # Testing suite
```

## Built-in Safeguards

### Development Mode (Enabled by Default)

With `DEV_MODE=true`:
- Email dispatch is simulated
- Financial transactions are disabled
- Social media publishing is prevented
- Complete action logging for audit

**Keep DEV_MODE=true during initial setup and testing!**

### Human-in-the-Loop Approval System

Critical operations require manual authorization:

1. AI generates strategy in `/vault/Plans/`
2. Strategy queued in `/vault/Pending_Approval/`
3. Manual review → move to `/vault/Approved/` or `/vault/Rejected/`
4. System executes only approved items

**Always requires approval:**
- Financial transfers to new payees
- Transactions exceeding $100
- Mass communications (>5 recipients)
- Public social media activity
- Legal documents/commitments

### Automatic Rate Limiting

Protection against excessive automation:
- Email: Maximum 10 per hour
- Payments: Maximum 3 per hour
- Social: Maximum 5 posts daily per platform

Adjust limits in `config/rate_limits.json`.

## Development Workflow

### Execute Test Suite

```bash
uv run pytest
```

### Code Quality Checks

```bash
uv run ruff check .
uv run ruff format .
```

### Static Type Analysis

```bash
uv run mypy backend/
```

## Implementation Roadmap

Progressive feature deployment strategy:

| Level | Timeline | Capabilities |
|------|-------|----------|
| **Bronze** | 8-12 hrs | Core vault setup, single watcher, 2-3 skills |
| **Silver** | 20-30 hrs | Multiple watchers, MCP integration, HITL flow |
| **Gold** | 40+ hrs | Odoo ERP, social platforms, executive briefings |
| **Platinum** | 60+ hrs | Cloud infrastructure, push notifications |

Reference `.specify/memory/constitution.md` for complete tier specifications.

## Design Philosophy

1. **Local-First Architecture**: Complete data sovereignty in your Obsidian vault
2. **Privacy by Design**: Credentials isolated in `.env`, excluded from version control
3. **Clear Layer Separation**: Perception → Intelligence → Execution
4. **Modular Skill System**: All AI functions implemented as discrete, reusable skills
5. **Approval-Based Execution**: Manual authorization for sensitive operations
6. **Safe Defaults**: DEV_MODE prevents unintended live actions

## Contributing Guidelines

Refer to `.specify/memory/constitution.md` for development standards and best practices.

## License

MIT

---

Developed for the Personal AI Employee Hackathon
