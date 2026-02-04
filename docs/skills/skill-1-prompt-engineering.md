# Skill 1: Prompt Engineering

Understanding when and how to apply prompt patterns, system messages, templates, few-shot examples, chain-of-thought, and grounding techniques.

## Microsoft Learn Modules

- **[Apply Prompt Engineering with Azure OpenAI Service](https://learn.microsoft.com/en-us/training/modules/apply-prompt-engineering-azure-openai/)** — Hands-on module covering prompt techniques in the context of Azure OpenAI.
- **[Prompt Engineering Techniques — Azure OpenAI Concepts](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/concepts/prompt-engineering?view=foundry-classic)** — Official reference on prompt construction patterns: few-shot, system messages, grounding data, chain-of-thought, etc.
- **[System Message Design for Azure OpenAI](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/concepts/advanced-prompt-engineering?view=foundry-classic)** — Deeper dive into system prompt design: role definition, tone, output format, and safety constraints.

## GitHub Repos

- **[microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners)** — 21-lesson course by Microsoft Cloud Advocates. Lessons 4–6 specifically cover prompt engineering fundamentals, advanced prompting, and text generation. Includes both Python and TypeScript code samples.
- **[microsoft/generative-ai-for-beginners-dotnet](https://github.com/microsoft/Generative-AI-for-beginners-dotnet)** — The .NET/C# edition of the above. Five hands-on lessons using Semantic Kernel and Microsoft.Extensions.AI with practical code you can run immediately.

## External References

- **[OpenAI Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering)** — OpenAI's own best-practices documentation covering roles, few-shot, structured outputs, and model-specific tips.

## Key Concepts to Master

| Concept | Description |
|---------|-------------|
| System Messages | Define the AI's role, personality, and constraints |
| Few-Shot Examples | Provide example input/output pairs to guide responses |
| Chain-of-Thought | Encourage step-by-step reasoning for complex problems |
| Grounding | Anchor responses in provided context or data |
| Output Formatting | Structure responses as JSON, markdown, lists, etc. |
| Temperature & Top-P | Control randomness and creativity in responses |

## Proficiency Levels

### Beginner
- Understand basic prompt structure (system + user messages)
- Can write simple prompts for common tasks
- Familiar with Azure OpenAI playground

### Intermediate
- Apply few-shot prompting effectively
- Design system messages for specific personas
- Use chain-of-thought for complex reasoning tasks

### Advanced
- Optimize prompts for token efficiency
- Implement prompt templates with dynamic variables
- Combine multiple techniques (grounding + few-shot + CoT)
- Evaluate and iterate on prompt performance
