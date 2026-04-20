# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Claude Code plugins repository containing custom multi-agent workflows for Android development. It defines a plugin named `my-fix-bug-plugin` with specialized agents for architecture design, code implementation, and code review.

## Repository Structure

```
.claude-plugin/marketplace.json     # Plugin marketplace configuration
my-fix-bug-plugin/
  .claude-plugin/plugin.json        # Plugin metadata
  agents/                           # Agent definitions
    android-architect.md            # Architecture design agent
    android-code-implementer.md     # Code implementation agent
    android-code-reviewer.md        # Code review agent
  commands/
    fix-bug.md                      # Workflow command orchestrating agents
```

## File Formats

### Plugin Configuration (`.claude-plugin/plugin.json`)
```json
{
  "name": "plugin-name",
  "version": "1.0.0",
  "description": "Plugin description",
  "author": { "name": "Author Name" }
}
```

### Marketplace Configuration (`.claude-plugin/marketplace.json`)
```json
{
  "name": "marketplace-name",
  "version": "1.0.0",
  "description": "Marketplace description",
  "owner": { "name": "Owner Name" },
  "plugins": [
    { "name": "plugin-name", "version": "1.0.0", "source": "./plugin-path" }
  ]
}
```

### Agent Definition (`agents/*.md`)
Frontmatter must include:
```yaml
---
name: "agent-name"
description: "When to use this agent..."
tools: "comma-separated list of allowed tools"
model: "sonnet"  # or other model
---
```

### Command Definition (`commands/*.md`)
Frontmatter must include:
```yaml
---
description: "What this command does"
---
```

## Agent Capabilities

- **android-architect**: Provides architectural guidance for Android apps using Clean Architecture + MVVM. Stored memory at `/home/meizu/AndroidStudioProjects/LoginApp/.claude/agent-memory/android-architect/`.

- **android-code-implementer**: Implements Android code following 5-step process (design → initial code → self-review → final code → reflection). Stored memory at `/home/meizu/AndroidStudioProjects/LoginApp/.claude/agent-memory/android-code-implementer/`.

- **android-code-reviewer**: Performs security, performance, and architecture compliance reviews. Stored memory at `/home/meizu/AndroidStudioProjects/LoginApp/.claude/agent-memory/android-code-reviewer/`.

## Workflow Command: `/fix-bug`

The `fix-bug` command orchestrates a 4-step workflow:
1. Invoke `@my-fix-bug-plugin:android-architect` for bug analysis and fix design
2. Invoke `@my-fix-bug-plugin:android-code-implementer` for code implementation
3. Ask user if they want `@my-fix-bug-plugin:android-code-reviewer` for code review
4. Ask user if they want to commit and push changes

## Adding New Agents

1. Create a new `.md` file in `my-fix-bug-plugin/agents/`
2. Include required frontmatter (name, description, tools, model)
3. Define agent behavior, responsibilities, and output format in markdown
4. Reference existing agents for structure and conventions

## Adding New Commands

1. Create a new `.md` file in `my-fix-bug-plugin/commands/`
2. Include required frontmatter (description)
3. Document the workflow steps in markdown
4. Use `@plugin-name:agent-name` syntax to invoke agents
