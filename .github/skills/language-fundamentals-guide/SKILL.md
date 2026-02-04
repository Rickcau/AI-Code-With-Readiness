---
name: language-fundamentals-guide
description: Expert guidance on C# and Python for AI development, including Semantic Kernel. Use this when users ask about coding, SDK usage, Semantic Kernel, plugins, or language-specific patterns.
---

# Language Fundamentals Guide

When helping users with C# and Python for AI development, provide expert guidance based on `docs/skills/skill-4-csharp-python.md`.

## Semantic Kernel Basics

### C# Setup
```csharp
using Microsoft.SemanticKernel;

var builder = Kernel.CreateBuilder();
builder.AddAzureOpenAIChatCompletion(
    deploymentName: "gpt-4",
    endpoint: "https://your-resource.openai.azure.com/",
    apiKey: "your-key"
);
var kernel = builder.Build();
```

### Python Setup
```python
from semantic_kernel import Kernel
from semantic_kernel.connectors.ai.open_ai import AzureChatCompletion

kernel = Kernel()
kernel.add_service(AzureChatCompletion(
    deployment_name="gpt-4",
    endpoint="https://your-resource.openai.azure.com/",
    api_key="your-key"
))
```

## Key Patterns

### Creating Plugins (C#)
```csharp
public class WeatherPlugin
{
    [KernelFunction, Description("Gets the weather for a city")]
    public string GetWeather([Description("City name")] string city)
    {
        return $"Weather in {city}: Sunny, 72°F";
    }
}

kernel.Plugins.AddFromType<WeatherPlugin>();
```

### Creating Plugins (Python)
```python
from semantic_kernel.functions import kernel_function

class WeatherPlugin:
    @kernel_function(description="Gets the weather for a city")
    def get_weather(self, city: str) -> str:
        return f"Weather in {city}: Sunny, 72°F"

kernel.add_plugin(WeatherPlugin(), "weather")
```

## Language Comparison

| Aspect | Python | C# |
|--------|--------|-----|
| **Setup** | pip install semantic-kernel | NuGet: Microsoft.SemanticKernel |
| **Async** | async/await with asyncio | Native async/await |
| **DI** | Manual or frameworks | Built-in Microsoft.Extensions.DI |
| **Best For** | Prototyping, notebooks | Production enterprise apps |

## When Helping Users

1. **Identify their language preference** - C# for enterprise, Python for prototyping
2. **Start with quick start** - Get them running before adding complexity
3. **Show equivalent code** - Help them translate between languages
4. **Recommend patterns** - Plugins for tools, prompts for templates

## Common Patterns

### Chat with History (C#)
```csharp
var chat = kernel.GetRequiredService<IChatCompletionService>();
var history = new ChatHistory("You are a helpful assistant.");
history.AddUserMessage("Hello!");
var response = await chat.GetChatMessageContentAsync(history);
history.AddAssistantMessage(response.Content);
```

### Function Calling
Enable automatic function calling so the model can use your plugins:
```csharp
var settings = new OpenAIPromptExecutionSettings 
{ 
    FunctionChoiceBehavior = FunctionChoiceBehavior.Auto() 
};
```

## Resources
- Full guide: `docs/skills/skill-4-csharp-python.md`
- [Semantic Kernel Quick Start](https://learn.microsoft.com/en-us/semantic-kernel/get-started/quick-start-guide)
- [microsoft/semantic-kernel](https://github.com/microsoft/semantic-kernel)
