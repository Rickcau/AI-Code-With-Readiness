---
name: ai-endpoints-guide
description: Expert guidance on Azure OpenAI REST APIs and raw HTTP interactions. Use this when users ask about API calls, curl, Bruno, Postman, streaming, embeddings, or function calling.
---

# AI Endpoints Guide

When helping users with Azure OpenAI REST APIs, provide expert guidance based on `docs/skills/skill-2-ai-endpoints.md`.

## Key Endpoints

### Chat Completions
```bash
POST /openai/deployments/{deployment}/chat/completions?api-version=2024-06-01

{
  "messages": [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "Hello!"}
  ],
  "temperature": 0.7,
  "max_tokens": 800
}
```

### Streaming
Add `"stream": true` to the payload. Response comes as Server-Sent Events:
```
data: {"choices":[{"delta":{"content":"Hello"}}]}
data: {"choices":[{"delta":{"content":" there"}}]}
data: [DONE]
```

### Embeddings
```bash
POST /openai/deployments/{embedding-deployment}/embeddings?api-version=2024-06-01

{
  "input": "Your text to embed"
}
```
Returns a float array (vector) representing the text semantically.

### Function Calling / Tools
```json
{
  "messages": [...],
  "tools": [{
    "type": "function",
    "function": {
      "name": "get_weather",
      "description": "Get current weather",
      "parameters": {...}
    }
  }]
}
```

## Authentication

### API Key (Header)
```
api-key: YOUR_API_KEY
```

### Azure AD / Entra ID
```
Authorization: Bearer {token}
```

## When Helping Users

1. **Start with basics** - Ensure they can make a simple chat completion call
2. **Build incrementally** - Add streaming, then tools, then On Your Data
3. **Debug systematically** - Check auth, endpoint URL, API version, payload structure
4. **Recommend tools** - Bruno, Postman, or curl for testing

## Common Issues

| Problem | Likely Cause | Solution |
|---------|--------------|----------|
| 401 Unauthorized | Bad API key or token | Verify key, check expiration |
| 404 Not Found | Wrong deployment name | Check deployment exists |
| 400 Bad Request | Invalid payload | Validate JSON structure |
| Rate limited | Too many requests | Implement retry with backoff |

## Resources
- Full guide: `docs/skills/skill-2-ai-endpoints.md`
- [Azure OpenAI REST API Reference](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/reference)
