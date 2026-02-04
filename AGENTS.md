# AGENTS.md

Instructions for AI agents working in this repository.

## Repository Purpose

This is a learning resource repository for CSAs preparing for AI Code With engagements. It contains curated courses, GitHub repos, and documentation links organized by skill area.

## Repository Structure

| Path | Purpose |
|------|---------|
| `AI_CodeWith_CSA_Readiness_Guide.md` | Main overview with quick links |
| `docs/skills/` | Detailed documentation for each of 5 core skills |
| `docs/learning-path.md` | Structured 5-week learning journey |
| `docs/resources/` | Categorized resource lists |
| `.github/skills/` | Copilot skills for topic guidance |
| `.github/agents/` | Custom agents (skill-assessor) |

## Available Skills

| Skill | Trigger |
|-------|---------|
| `learning-path-advisor` | Learning paths, preparation, where to start |
| `prompt-engineering-guide` | Prompts, system messages, few-shot, CoT |
| `ai-endpoints-guide` | REST APIs, curl, streaming, function calling |
| `rag-guide` | RAG, embeddings, vector search, chunking |
| `language-fundamentals-guide` | C#, Python, Semantic Kernel |
| `copilot-agentic-guide` | Copilot CLI, agent mode, instructions |

## Available Agents

| Agent | How to Use |
|-------|------------|
| `skill-assessor` | Run `/agent` → select skill-assessor |

## Agent Guidelines

### When Asked About Learning Resources
- Direct beginners to `docs/learning-path.md` for the structured 5-week path
- Reference specific skill files in `docs/skills/` for detailed resources
- Suggest the `skill-assessor` agent for personalized recommendations

### When Updating Documentation
- Maintain existing markdown structure and formatting
- Verify links are accessible and point to current resources
- Update the "Last updated" date at the bottom of modified files
- Keep table formatting consistent

### When Explaining Concepts
- Draw from the resources listed in the skill documentation
- Provide practical examples aligned with Azure OpenAI and Semantic Kernel
- Reference both C# and Python approaches when applicable
- Use code examples from the skills when helpful

## Do Not
- Add resources without verifying they are maintained and relevant
- Remove existing resources without explicit user request
- Change the overall structure without discussion
- Provide outdated API examples (verify against current docs)
