# Copilot Instructions

This repository contains the **AI Code With Engagement — CSA Readiness Guide**, a curated learning path for Cloud Solution Architects preparing for AI Code With engagements.

## Repository Structure

```
AI-Code-With-Readiness/
├── .github/
│   ├── copilot-instructions.md   # This file
│   ├── agents/
│   │   └── skill-assessor.md     # Interactive skill assessment
│   └── skills/                    # Topic-specific guidance
│       ├── learning-path-advisor/
│       ├── prompt-engineering-guide/
│       ├── ai-endpoints-guide/
│       ├── rag-guide/
│       ├── language-fundamentals-guide/
│       └── copilot-agentic-guide/
├── docs/
│   ├── skills/                    # Detailed skill documentation
│   │   ├── skill-1-prompt-engineering.md
│   │   ├── skill-2-ai-endpoints.md
│   │   ├── skill-3-rag.md
│   │   ├── skill-4-csharp-python.md
│   │   └── skill-5-copilot-agentic.md
│   ├── resources/
│   │   └── comprehensive-repos.md
│   └── learning-path.md
├── AGENTS.md
├── README.md
└── AI_CodeWith_CSA_Readiness_Guide.md  # Main overview
```

## How to Help Users

### For Skill Assessment
Direct users to run `/agent` and select `skill-assessor` for an interactive proficiency assessment with personalized recommendations.

### For Learning Guidance
The `learning-path-advisor` skill auto-loads when users ask about learning paths, preparation, or which resources to use.

### For Topic-Specific Help
Topic skills auto-load when relevant:
- `prompt-engineering-guide` - Prompts, system messages, few-shot, CoT
- `ai-endpoints-guide` - REST APIs, curl, streaming, function calling
- `rag-guide` - RAG, embeddings, vector search, Azure AI Search
- `language-fundamentals-guide` - C#, Python, Semantic Kernel
- `copilot-agentic-guide` - Copilot CLI, agent mode, custom instructions

### For Detailed Resources
Reference the modular documentation in `docs/skills/` for comprehensive resource lists and proficiency levels.

## Content Standards

- Use clear, concise language appropriate for technical professionals
- Include both C# and Python examples when discussing code
- Prioritize Microsoft-maintained resources over third-party
- Reference specific files using `@docs/skills/skill-X.md` syntax

## Key Topics Covered

1. **Prompt Engineering** - System messages, few-shot, chain-of-thought, grounding
2. **AI Endpoints** - Azure OpenAI REST APIs, streaming, function calling
3. **RAG** - Embeddings, vector search, hybrid search, chunking
4. **C# and Python** - Semantic Kernel, async patterns, Azure SDKs
5. **GitHub Copilot** - Agent mode, CLI, custom instructions, skills
