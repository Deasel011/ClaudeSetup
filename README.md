# Philippe's Claude Code Agent Configuration

This folder contains a curated set of Claude Code agents and commands that can be copied to your personal `~/.claude/` directory to enhance your AI-assisted development workflow.

## Quick Start

### Copy Agents to Your Profile

```bash
# On Windows (PowerShell)
Copy-Item -Path .\agents\* -Destination $env:USERPROFILE\.claude\agents\ -Recurse

# On macOS/Linux
cp -r ./agents/* ~/.claude/agents/
```

### Copy Commands to Your Profile

```bash
# On Windows (PowerShell)
Copy-Item -Path .\commands\* -Destination $env:USERPROFILE\.claude\commands\ -Recurse

# On macOS/Linux
cp -r ./commands/* ~/.claude/commands/
```

### Copy Skills to Your Profile

```bash
# On Windows (PowerShell)
Copy-Item -Path .\skills\* -Destination $env:USERPROFILE\.claude\skills\ -Recurse

# On macOS/Linux
cp -r ./skills/* ~/.claude/skills/
```

## What's Included

### Agents

| Agent | Model | Purpose |
|-------|-------|---------|
| `azure-devops-workitem-creator` | opus | Create and manage Azure DevOps work items with proper structure |
| `code-guardian` | opus | Rigorous code review with strict quality standards |
| `go-craftsman` | opus | Go development with TDD, security-first approach |
| `go-reviewer` | haiku | Fast Go code review for Effective Go compliance |
| `physical-access-control-optimizer` | opus | Review access control code for security best practices |
| `principal-architect` | opus | High-level architecture decisions and tech stack selection |
| `scrum-master` | opus | Work breakdown, sprint planning, agent orchestration |
| `softwire-v2-project-manager` | opus | Requirements gathering for Softwire V2 project |
| `test-runner` | sonnet | Run tests, identify failures, fix broken tests |

### Commands

| Command | Purpose |
|---------|---------|
| `/go-review` | Review Go code for Effective Go compliance (uses go-reviewer agent) |

### Skills

| Skill | Purpose |
|-------|---------|
| `gg` | Session handoff - update changelog and create resume file for continuity |
| `sprint` | Parallel task execution with coordinator-worker pattern |
| `review-azure-devops-pr` | Review Azure DevOps pull requests with comprehensive context gathering |

## Agent Categories

### Development Agents
- **go-craftsman**: For implementing Go features with TDD and security focus
- **go-reviewer**: Quick checks for Effective Go compliance
- **test-runner**: Automated test execution and failure fixing

### Review Agents
- **code-guardian**: Final quality gate for code reviews
- **physical-access-control-optimizer**: Security review for PACS code

### Planning Agents
- **scrum-master**: Work breakdown and sprint planning
- **principal-architect**: Technical architecture decisions
- **softwire-v2-project-manager**: Requirements elicitation

### Operations Agents
- **azure-devops-workitem-creator**: Work item management in Azure DevOps

### Skills
- **gg**: Session handoff for documenting work and creating continuity between sessions
- **sprint**: Parallel task execution using coordinator-worker pattern for batch processing
- **review-azure-devops-pr**: Comprehensive PR review workflow for Azure DevOps

## Customizing for Your Team

### Using the CLAUDE.md Template

Copy `CLAUDE.md.template` to your repository root as `CLAUDE.md` and fill in the project-specific sections:

```bash
cp CLAUDE.md.template /path/to/your/repo/CLAUDE.md
```

Then edit to add:
- Project overview
- Build commands
- Test commands
- Architecture documentation
- Key patterns

### Creating Team-Specific Agents

To create your own agents:

1. Create a new `.md` file in `~/.claude/agents/`
2. Use this frontmatter structure:

```yaml
---
name: your-agent-name
description: "When to use this agent with examples"
model: opus|sonnet|haiku
color: red|orange|yellow|green|blue|cyan
tools: Read, Edit, Bash, Grep, Glob  # Optional: restrict tools
---

Your agent's system prompt goes here...
```

### Creating Custom Commands

Create commands in `~/.claude/commands/`:

```yaml
---
description: What this command does
argument-hint: [expected arguments]
---

Instructions for what to do with $ARGUMENTS
```

## Best Practices

1. **Model Selection**:
   - `opus`: Complex tasks requiring deep reasoning
   - `sonnet`: Balanced capability and speed
   - `haiku`: Quick, focused tasks

2. **Tool Restrictions**: Use `tools:` to limit agent capabilities when you want focused behavior

3. **Color Coding**: Use colors consistently:
   - Red: Critical/review tasks
   - Yellow: Development tasks
   - Green: Planning tasks
   - Blue: Architecture tasks
   - Orange: Domain-specific tasks

## Contributing

When adding new agents:

1. Test the agent thoroughly
2. Write clear examples in the description
3. Document when to use (and when NOT to use) the agent
4. Add an entry to this README
