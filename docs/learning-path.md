# Suggested Learning Path

A structured 5-week journey to build the foundational skills needed before shadowing an AI Code With engagement.

## Overview

| Week | Focus Area | Primary Skill |
|------|------------|---------------|
| 1-2 | Prompt Engineering Foundations | Skill 1 |
| 2-3 | Raw API Interactions | Skill 2 |
| 3-4 | RAG End-to-End | Skill 3 |
| 4-5 | Semantic Kernel & Language Skills | Skill 4 |
| Ongoing | GitHub Copilot Agent Mode | Skill 5 |

---

## Week 1–2: Prompt Engineering Foundations

**Goal:** Build a strong foundation in prompt engineering techniques.

### Activities
1. Work through Lessons 1–6 of [generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners)
2. Complete the [Apply Prompt Engineering with Azure OpenAI Service](https://learn.microsoft.com/en-us/training/modules/apply-prompt-engineering-azure-openai/) module
3. Experiment in Azure OpenAI Studio playground

### Milestones
- [ ] Can write effective system messages
- [ ] Understands few-shot prompting
- [ ] Can apply chain-of-thought reasoning

**Detailed resources:** [Skill 1: Prompt Engineering](skills/skill-1-prompt-engineering.md)

---

## Week 2–3: Raw API Interactions

**Goal:** Understand Azure OpenAI at the REST API level before using SDKs.

### Activities
1. Set up Bruno or Postman for API testing
2. Make raw REST calls to Azure OpenAI:
   - Chat completions (non-streaming)
   - Streaming responses
   - Embeddings
   - Function calling / tools
3. Reference the [REST API docs](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/reference?view=foundry-classic)

### Milestones
- [ ] Can make authenticated API calls
- [ ] Understands request/response structure
- [ ] Can implement streaming responses

**Detailed resources:** [Skill 2: AI Endpoints](skills/skill-2-ai-endpoints.md)

---

## Week 3–4: RAG End-to-End

**Goal:** Understand RAG architecture from document ingestion to response generation.

### Activities
1. Deploy and explore [azure-search-openai-demo](https://github.com/Azure-Samples/azure-search-openai-demo)
2. Walk through the [RAG notebooks](https://github.com/Azure-Samples/rag-with-azure-ai-search-notebooks)
3. Study [RAG architecture guide](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-solution-design-and-evaluation-guide)

### Milestones
- [ ] Can explain the RAG pipeline
- [ ] Understands chunking strategies
- [ ] Knows when to use hybrid search vs. pure vector

**Detailed resources:** [Skill 3: RAG](skills/skill-3-rag.md)

---

## Week 4–5: Semantic Kernel & Language Skills

**Goal:** Build AI applications with Microsoft's orchestration SDK in both C# and Python.

### Activities
1. Complete the [Semantic Kernel Quick Start](https://learn.microsoft.com/en-us/semantic-kernel/get-started/quick-start-guide) in both languages
2. Build a small agent with plugins
3. Work through [SemanticKernelCookBook](https://github.com/microsoft/SemanticKernelCookBook) labs

### Milestones
- [ ] Can create a basic agent in C# and Python
- [ ] Understands plugins and function calling
- [ ] Can implement memory/RAG with Semantic Kernel

**Detailed resources:** [Skill 4: C# and Python](skills/skill-4-csharp-python.md)

---

## Ongoing: GitHub Copilot Agent Mode

**Goal:** Use GitHub Copilot as your AI pair programmer throughout the learning journey.

### Activities
1. Use Copilot agent mode daily during all activities above
2. Create custom instructions for your learning repos
3. Practice plan mode for complex tasks
4. Build muscle memory for prompt-driven development

### Milestones
- [ ] Comfortable with agent mode workflow
- [ ] Uses plan mode for complex tasks
- [ ] Has created custom instructions or skills

**Detailed resources:** [Skill 5: GitHub Copilot Agentic Coding](skills/skill-5-copilot-agentic.md)

---

## After the 5 Weeks

### Validate Your Skills
- Take the [Develop Generative AI Solutions](https://learn.microsoft.com/en-us/credentials/applied-skills/develop-generative-ai-solutions-with-azure-openai-service/) Applied Skills assessment
- Consider the [AI Agents with Semantic Kernel](https://learn.microsoft.com/en-us/credentials/applied-skills/develop-ai-agents-using-microsoft-azure-openai-and-semantic-kernel/) credential

### Continue Learning
- Explore [ai-agents-for-beginners](https://github.com/microsoft/ai-agents-for-beginners) for multi-agent patterns
- Dive deeper into specific areas based on engagement needs

---

*Use the skill-assessor agent (`/agent` → skill-assessor) to evaluate your current proficiency and get personalized recommendations.*
