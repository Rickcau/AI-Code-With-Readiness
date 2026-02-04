# Skill 4: Strong Fundamentals in C# and Python

Both languages are critical for AI Code With engagements. C# for enterprise .NET customers and Python for data science / rapid prototyping scenarios.

## Python for AI

- **[microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners)** — All 21 lessons have Python code samples. Great for learning AI-specific Python patterns.
- **[MicrosoftLearning/mslearn-openai](https://github.com/MicrosoftLearning/mslearn-openai)** — Python lab exercises for Azure OpenAI.

## C# / .NET for AI

- **[microsoft/Generative-AI-for-beginners-dotnet](https://github.com/microsoft/Generative-AI-for-beginners-dotnet)** — Five lessons covering text generation, multimodal capabilities, semantic search, RAG, and multi-agent systems — all in .NET with Semantic Kernel.
- **[Azure-Samples/azure-search-openai-demo-csharp](https://github.com/Azure-Samples/azure-search-openai-demo-csharp)** — The .NET version of the flagship RAG demo.

## Semantic Kernel (Critical for Both Languages)

Semantic Kernel is Microsoft's SDK for integrating LLMs into applications. It supports C#, Python, and Java.

- **[microsoft/semantic-kernel](https://github.com/microsoft/semantic-kernel)** — The main repo. Includes concept samples, plugin examples, and agent framework code for both C# and Python.
- **[Semantic Kernel Quick Start Guide](https://learn.microsoft.com/en-us/semantic-kernel/get-started/quick-start-guide)** — Build your first AI agent in C#, Python, or Java in minutes.
- **[Semantic Kernel In-Depth Samples](https://learn.microsoft.com/en-us/semantic-kernel/get-started/detailed-samples)** — Advanced concept samples for each SDK (plugins, planners, memory, agents).
- **[microsoft/SemanticKernelCookBook](https://github.com/microsoft/SemanticKernelCookBook)** — Beginner's cookbook covering plugins, planners, RAG with embeddings, and hands-on labs in .NET, Python, and Java.
- **[microsoft/semantic-kernel-starters](https://github.com/microsoft/semantic-kernel-starters)** — Self-contained starter projects: C# console, C# Azure Functions, Python hello world, TypeScript chat.
- **[johnmaeda/SK-Recipes](https://github.com/johnmaeda/SK-Recipes)** — C# Jupyter notebooks organized as "recipes" for learning Semantic Kernel.

## Applied Skills Credentials

- **[Develop Generative AI Solutions with Azure OpenAI Service](https://learn.microsoft.com/en-us/credentials/applied-skills/develop-generative-ai-solutions-with-azure-openai-service/)** — Interactive lab-based assessment (C# or Python).
- **[Develop AI Agents with Azure OpenAI and Semantic Kernel](https://learn.microsoft.com/en-us/credentials/applied-skills/develop-ai-agents-using-microsoft-azure-openai-and-semantic-kernel/)** — Lab-based assessment focused on Semantic Kernel + Azure OpenAI (C#).

## Language Comparison for AI Development

| Aspect | Python | C# |
|--------|--------|-----|
| **Ecosystem** | Dominant in ML/AI research | Strong in enterprise apps |
| **Prototyping** | Faster iteration | More structured |
| **Performance** | Slower runtime | Better performance |
| **Async** | asyncio | Native async/await |
| **Semantic Kernel** | Full support | Full support (primary) |
| **Azure SDKs** | Complete | Complete |

## Key Libraries by Language

### Python
```
openai              # OpenAI API client
azure-identity      # Azure authentication
semantic-kernel     # Microsoft's AI orchestration
langchain           # Alternative orchestration
chromadb            # Vector database
```

### C#
```
Azure.AI.OpenAI           // Azure OpenAI client
Microsoft.SemanticKernel  // AI orchestration
Microsoft.Extensions.AI   // Unified AI abstractions
Azure.Search.Documents    // Azure AI Search
```

## Proficiency Levels

### Beginner
- Can write basic scripts in both languages
- Familiar with package managers (pip, NuGet)
- Can run and modify sample code

### Intermediate
- Implements async/await patterns correctly
- Uses dependency injection (C#) or proper module structure (Python)
- Integrates Azure SDKs effectively

### Advanced
- Designs production-ready applications
- Implements proper error handling and logging
- Writes unit tests for AI components
- Understands performance optimization
