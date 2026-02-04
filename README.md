# AI Code With CSA Readiness

A curated learning resource repository for Cloud Solution Architects preparing for AI Code With engagements.

## 📋 Prerequisites

Before using this repository with GitHub Copilot CLI, ensure you have:

### 1. GitHub Copilot Subscription
- An **active Copilot subscription** is required. See [Copilot plans](https://github.com/features/copilot/plans).
- If using Copilot via your organization, ensure your admin has enabled GitHub Copilot CLI.

### 2. GitHub Copilot CLI Installed

**Windows (WinGet):**
```bash
winget install GitHub.Copilot
```

**macOS/Linux (Homebrew):**
```bash
brew install copilot-cli
```

**npm (all platforms):**
```bash
npm install -g @github/copilot
```

**macOS/Linux (install script):**
```bash
curl -fsSL https://gh.io/copilot-install | bash
```

For detailed installation instructions, see the [official Copilot CLI documentation](https://docs.github.com/en/copilot/how-tos/set-up/install-copilot-cli).

### 3. PowerShell v6+ (Windows only)
Windows users need PowerShell v6 or higher. Check your version:
```powershell
$PSVersionTable.PSVersion
```

---

## 🚀 Quick Start

### Using GitHub Copilot CLI

This repository is optimized for use with GitHub Copilot CLI:

1. **Clone and open the repo**
   ```bash
   git clone <repo-url>
   cd AI-Code-With-Readiness
   copilot
   ```

2. **Assess your skills**
   ```
   /agent
   ```
   Select `skill-assessor` for an interactive proficiency assessment with personalized recommendations.

3. **Get topic-specific help**
   
   Just ask about any topic - relevant skills will auto-load:
   - "How do I implement RAG with Azure AI Search?"
   - "Explain few-shot prompting"
   - "Help me set up Semantic Kernel in C#"

4. **Reference specific content**
   ```
   @docs/skills/skill-3-rag.md explain the RAG pipeline
   ```

## 📚 What's Included

### Core Skills

| Skill | Topic | Documentation |
|-------|-------|---------------|
| 1 | Prompt Engineering | [Full Guide](docs/skills/skill-1-prompt-engineering.md) |
| 2 | AI Endpoints & REST APIs | [Full Guide](docs/skills/skill-2-ai-endpoints.md) |
| 3 | RAG (Retrieval Augmented Generation) | [Full Guide](docs/skills/skill-3-rag.md) |
| 4 | C# and Python Fundamentals | [Full Guide](docs/skills/skill-4-csharp-python.md) |
| 5 | GitHub Copilot Agentic Coding | [Full Guide](docs/skills/skill-5-copilot-agentic.md) |

### Learning Resources

- **[Main Guide](AI_CodeWith_CSA_Readiness_Guide.md)** - Overview with quick links to all resources
- **[5-Week Learning Path](docs/learning-path.md)** - Structured journey from beginner to ready
- **[Course Repositories](docs/resources/comprehensive-repos.md)** - Microsoft's comprehensive AI courses

## 🤖 Copilot Integration

### Skills (Auto-load when relevant)

| Skill | Triggers On |
|-------|-------------|
| `learning-path-advisor` | Learning paths, where to start, preparation |
| `prompt-engineering-guide` | Prompts, system messages, few-shot |
| `ai-endpoints-guide` | REST APIs, curl, streaming |
| `rag-guide` | RAG, embeddings, vector search |
| `language-fundamentals-guide` | C#, Python, Semantic Kernel |
| `copilot-agentic-guide` | Copilot CLI, agent mode |

### Custom Agent

| Agent | Description | How to Use |
|-------|-------------|------------|
| `skill-assessor` | Interactive skill assessment | `/agent` → select skill-assessor |

## 📁 Repository Structure

```
AI-Code-With-Readiness/
├── .github/
│   ├── copilot-instructions.md   # Repo-wide Copilot context
│   ├── agents/
│   │   └── skill-assessor.md     # Skill assessment agent
│   └── skills/                    # Topic-specific skills
├── docs/
│   ├── skills/                    # Detailed skill documentation
│   ├── resources/                 # Categorized resource lists
│   └── learning-path.md          # 5-week structured path
├── AGENTS.md                      # Agent guidelines
├── README.md                      # This file
└── AI_CodeWith_CSA_Readiness_Guide.md
```

## 🎯 Target Audience

This repository is designed for Microsoft CSAs who want to:
- Prepare for AI Code With customer engagements
- Build hands-on skills with Azure OpenAI, RAG, and Semantic Kernel
- Learn to use GitHub Copilot effectively for AI development

## 📖 Suggested Learning Path

| Week | Focus | Primary Skill |
|------|-------|---------------|
| 1-2 | Prompt Engineering | Skill 1 |
| 2-3 | Raw API Interactions | Skill 2 |
| 3-4 | RAG End-to-End | Skill 3 |
| 4-5 | Semantic Kernel | Skill 4 |
| Ongoing | Copilot Agent Mode | Skill 5 |

See [docs/learning-path.md](docs/learning-path.md) for the detailed week-by-week guide.

## 🔗 Key External Resources

- [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) - 21-lesson Python/TypeScript course
- [azure-search-openai-demo](https://github.com/Azure-Samples/azure-search-openai-demo) - Reference RAG implementation
- [microsoft/semantic-kernel](https://github.com/microsoft/semantic-kernel) - AI orchestration SDK

---

*Last updated: February 2026*
