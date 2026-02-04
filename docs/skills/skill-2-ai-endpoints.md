# Skill 2: Understanding AI Endpoints & Raw HTTP Requests

Being able to interact with chat completion, embedding, and image generation APIs using raw REST calls (e.g., via Bruno, curl, or Postman) before layering on SDKs and frameworks.

## Key Documentation

- **[Azure OpenAI REST API Reference (GA)](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/reference?view=foundry-classic)** — The canonical reference for chat completions, completions, embeddings, and image generation endpoints. Includes full payload schemas, streaming vs. non-streaming response handling, and authentication patterns.
- **[Azure OpenAI REST API Reference (Preview)](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/reference-preview?view=foundry-classic)** — Preview API features including the Responses API and On Your Data extensions.
- **[Azure OpenAI Responses API](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/how-to/responses?view=foundry-classic)** — New stateful API that unifies chat completions and assistants. Includes curl examples you can paste directly into Bruno.
- **[OpenAI API Reference](https://platform.openai.com/docs/api-reference/introduction)** — The upstream OpenAI REST API docs. Understanding this helps you reason about what Azure OpenAI wraps.

## What to Practice with Bruno / curl

1. **Chat Completions** — POST to `/openai/deployments/{deployment}/chat/completions?api-version=2024-06-01` with a messages array (system + user). Observe the response structure: `choices[0].message.content`.
2. **Streaming** — Add `"stream": true` to the same payload. Observe `data: [DONE]` and how each chunk arrives as a Server-Sent Event with a `delta` object.
3. **Embeddings** — POST to the embeddings endpoint with `"input": "your text"`. Understand the float array returned and how dimensions work.
4. **Function Calling / Tool Use** — Add a `tools` array to chat completions and observe how the model returns `tool_calls` instead of content.
5. **On Your Data** — Add `data_sources` to chat completions to see how RAG is handled natively at the API level.

## GitHub Repos

- **[MicrosoftLearning/mslearn-openai](https://github.com/MicrosoftLearning/mslearn-openai)** — Exercise files for the "Develop AI Solutions with Azure OpenAI" learning path. Includes REST-based labs in both C# and Python.
- **[Azure OpenAI On Your Data REST Reference](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/references/on-your-data)** — Python and REST examples for integrating Azure AI Search directly into chat completions payloads.

## Microsoft Learn Path

- **[Develop Generative AI Apps in Azure (AI-3016)](https://learn.microsoft.com/en-us/training/paths/develop-ai-solutions-azure-openai/)** — End-to-end learning path covering model selection, SDK usage, prompt engineering, RAG, responsible AI, and evaluation. Exercises use both REST and SDK approaches.
- **[Course AI-102T00: Develop AI Solutions in Azure](https://learn.microsoft.com/en-us/training/courses/ai-102t00)** — The full instructor-led course for building AI solutions on Azure with C# or Python.

## API Endpoints Reference

| Endpoint | Purpose | Key Parameters |
|----------|---------|----------------|
| `/chat/completions` | Conversational AI | messages, temperature, max_tokens |
| `/embeddings` | Text vectorization | input, model |
| `/images/generations` | Image creation | prompt, size, n |
| `/audio/transcriptions` | Speech-to-text | file, model |

## Proficiency Levels

### Beginner
- Can make basic chat completion calls via Postman/Bruno
- Understands API key authentication
- Can read and interpret API responses

### Intermediate
- Implements streaming responses
- Uses function calling / tools
- Understands token counting and limits

### Advanced
- Implements retry logic and error handling
- Uses On Your Data for RAG scenarios
- Can debug API issues from raw HTTP traces
- Understands API versioning implications
