---
name: copilot-agentic-guide
description: Expert guidance on GitHub Copilot agent mode, CLI, custom instructions, and skills. Use this when users ask about Copilot, agent mode, custom instructions, AGENTS.md, or agentic workflows.
---

# GitHub Copilot Agentic Guide

When helping users with GitHub Copilot agent features, provide expert guidance based on `docs/skills/skill-5-copilot-agentic.md`.

## Copilot CLI Key Commands

| Command | Purpose |
|---------|---------|
| `/agent` | Browse and select custom agents |
| `/plan` | Create implementation plan before coding |
| `/skills` | Manage skills |
| `/mcp` | Configure MCP servers |
| `@file.md` | Include file in context |
| `Shift+Tab` | Toggle plan mode |

## Repository Configuration

### File Locations
```
your-repo/
├── .github/
│   ├── copilot-instructions.md   # Repo-wide instructions
│   ├── agents/                    # Custom agents
│   │   └── my-agent.md
│   └── skills/                    # Project skills
│       └── my-skill/
│           └── SKILL.md
└── AGENTS.md                      # Agent guidelines (root)
```

### Custom Instructions (.github/copilot-instructions.md)
```markdown
# Project Context
This is a Python FastAPI application using Azure OpenAI.

## Coding Standards
- Use type hints for all functions
- Follow PEP 8 style guidelines
- Include docstrings for public functions

## When Making Changes
- Run pytest before committing
- Update API documentation for endpoint changes
```

### Skills (.github/skills/my-skill/SKILL.md)
```markdown
---
name: my-skill
description: What this skill does. Use when [trigger conditions].
---

Instructions for the skill...
```

### Custom Agents (.github/agents/my-agent.md)
```markdown
---
name: code-reviewer
description: Reviews code for best practices
tools: [grep, view]  # Limit available tools
---

Review code changes focusing on:
1. Security vulnerabilities
2. Performance issues
3. Code clarity
```

## When Helping Users

1. **Understand their workflow** - Are they using CLI, VS Code, or coding agent?
2. **Start with instructions** - copilot-instructions.md is the foundation
3. **Add skills for repeated tasks** - Skills are for specialized, repeatable guidance
4. **Create agents for workflows** - Agents are for different "modes" of operation

## Best Practices

### For Custom Instructions
- Keep repo-wide, always relevant
- Include project context and standards
- Specify preferred patterns and tools

### For Skills
- One skill per specialized task
- Include clear trigger conditions in description
- Add scripts/resources as needed

### For Agents
- Define specific persona/role
- Limit tools if appropriate
- Good for: reviewing, refactoring, testing

## Plan Mode Workflow

1. Enter plan mode: `Shift+Tab` or `/plan`
2. Describe what you want to build
3. Review Copilot's proposed approach
4. Iterate on the plan
5. Exit plan mode and implement: `Shift+Tab`

## Resources
- Full guide: `docs/skills/skill-5-copilot-agentic.md`
- [GitHub Copilot CLI docs](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-copilot-cli)
- [github/awesome-copilot](https://github.com/github/awesome-copilot)
