# Skill 5: VS Code + GitHub Copilot for Agentic Coding

Leveraging GitHub Copilot's agent mode, coding agent, and skills to accelerate AI development learning and build skills faster.

## Microsoft Learn

- **[Building Applications with GitHub Copilot Agent Mode](https://learn.microsoft.com/en-us/training/modules/github-copilot-agent-mode/)** — Official module on prompting autonomous development tasks, using documentation for guidance, and understanding how agent mode iterates on your codebase.

## GitHub Resources

- **[GitHub Copilot Coding Agent 101](https://github.blog/ai-and-ml/github-copilot/github-copilot-coding-agent-101-getting-started-with-agentic-workflows-on-github/)** — Getting started guide for the asynchronous coding agent that picks up issues, writes code, and opens PRs.
- **[Agent Skills in VS Code](https://code.visualstudio.com/docs/copilot/customization/agent-skills)** — How to create and use Agent Skills to teach Copilot specialized capabilities. Skills are portable across Copilot in VS Code, Copilot CLI, and the coding agent.
- **[github/awesome-copilot](https://github.com/github/awesome-copilot)** — Community collection of skills, custom agents, instructions, and prompts.

## Practical Tips for CSAs

- **Use Agent Mode daily** — Practice using `@workspace` and agent mode for refactoring, test generation, and code explanation. The more you use it, the better you understand prompt-to-code patterns.
- **Create custom instructions** — Set up an `AGENTS.md` or `.github/copilot-instructions.md` in your repos to guide Copilot's behavior for your project context.
- **Plan mode first** — Use plan mode to review Copilot's proposed approach before it starts coding. This teaches you to think about task decomposition.
- **Shadow your own learning** — When working through any of the repos above, use Copilot to help you understand the code, generate tests, and explore alternatives.

## GitHub Copilot CLI Features

| Feature | Description | How to Use |
|---------|-------------|------------|
| **Agent Mode** | Autonomous task execution | Default mode in CLI |
| **Plan Mode** | Review approach before coding | `Shift+Tab` or `/plan` |
| **Skills** | Specialized task guidance | Auto-loaded when relevant |
| **Custom Agents** | Tailored workflows | `/agent` to select |
| **MCP Servers** | Extended capabilities | `/mcp add` to configure |
| **@ Mentions** | Include file context | `@path/to/file.md` |

## Repository Configuration Files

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

## Key Concepts

| Concept | Description |
|---------|-------------|
| **Custom Instructions** | Guide Copilot's behavior for your project |
| **Skills** | Reusable task-specific guidance with scripts |
| **Custom Agents** | Specialized Copilot personas for specific workflows |
| **MCP (Model Context Protocol)** | Extend Copilot with external tools |
| **Delegation** | Hand off tasks to coding agent on GitHub |

## Proficiency Levels

### Beginner
- Uses Copilot for code completion
- Familiar with basic chat interactions
- Can use `@workspace` for context

### Intermediate
- Creates custom instructions for projects
- Uses plan mode effectively
- Understands when to use agent mode vs. chat

### Advanced
- Creates custom skills and agents
- Configures MCP servers for extended capabilities
- Delegates complex tasks to coding agent
- Optimizes prompts for agent workflows
