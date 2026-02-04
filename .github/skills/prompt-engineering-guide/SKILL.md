---
name: prompt-engineering-guide
description: Expert guidance on prompt engineering techniques for Azure OpenAI. Use this when users ask about prompts, system messages, few-shot examples, chain-of-thought, or grounding techniques.
---

# Prompt Engineering Guide

When helping users with prompt engineering, provide expert guidance based on the concepts in `docs/skills/skill-1-prompt-engineering.md`.

## Core Techniques to Teach

### System Messages
- Define the AI's role, personality, and constraints
- Set output format expectations
- Include safety guardrails

```
You are a helpful assistant that explains technical concepts clearly.
Always provide examples when explaining. 
Format responses using markdown with headers and bullet points.
```

### Few-Shot Prompting
- Provide 2-3 example input/output pairs
- Examples should match the task pattern
- Be consistent in formatting

### Chain-of-Thought
- Use "Let's think step by step" or similar
- Break complex problems into reasoning steps
- Especially useful for math, logic, and analysis

### Grounding
- Provide context/data for the model to reference
- Use delimiters to separate context from instructions
- Tell the model to only use provided information

## When Helping Users

1. **Understand their use case** - What task are they trying to accomplish?
2. **Identify the right technique** - Match technique to problem type
3. **Provide concrete examples** - Show before/after prompt improvements
4. **Explain the "why"** - Help them understand principles, not just patterns

## Quick Reference

| Problem | Technique | Example |
|---------|-----------|---------|
| Inconsistent outputs | System message + examples | Define format explicitly |
| Wrong reasoning | Chain-of-thought | "Let's solve this step by step" |
| Hallucinations | Grounding | Provide source documents |
| Off-topic responses | System message constraints | "Only discuss X topic" |

## Resources
- Full guide: `docs/skills/skill-1-prompt-engineering.md`
- [Apply Prompt Engineering with Azure OpenAI](https://learn.microsoft.com/en-us/training/modules/apply-prompt-engineering-azure-openai/)
- [OpenAI Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering)
