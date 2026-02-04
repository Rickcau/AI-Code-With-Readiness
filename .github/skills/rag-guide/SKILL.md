---
name: rag-guide
description: Expert guidance on RAG (Retrieval Augmented Generation) architecture and implementation. Use this when users ask about RAG, vector search, embeddings, chunking, Azure AI Search, or hybrid search.
---

# RAG Guide

When helping users with RAG, provide expert guidance based on `docs/skills/skill-3-rag.md`.

## RAG Pipeline Overview

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Ingest    │ → │    Chunk    │ → │    Embed    │ → │    Store    │
│  Documents  │    │   Content   │    │   Vectors   │    │   Index     │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
                                                                 │
┌─────────────┐    ┌─────────────┐    ┌─────────────┐            │
│   Generate  │ ← │   Ground    │ ← │  Retrieve   │ ←──────────┘
│   Response  │    │   Prompt    │    │   Context   │
└─────────────┘    └─────────────┘    └─────────────┘
```

## Key Decisions

### Chunking Strategy
| Strategy | Best For | Chunk Size |
|----------|----------|------------|
| Fixed-size | General purpose | 500-1000 tokens |
| Sentence-based | Precise retrieval | Varies |
| Semantic | Complex documents | Based on meaning |

### Search Type
| Type | Use When |
|------|----------|
| **Vector** | Semantic similarity matters most |
| **Keyword (BM25)** | Exact term matching needed |
| **Hybrid** | Best of both (recommended default) |

### Embedding Models
- `text-embedding-ada-002` - 1536 dimensions, general purpose
- `text-embedding-3-small` - 1536 dimensions, newer/better
- `text-embedding-3-large` - 3072 dimensions, highest quality

## Implementation Approaches

### 1. Azure OpenAI "On Your Data"
- Simplest approach - no custom code for retrieval
- Add `data_sources` to chat completion request
- Azure manages embeddings and search

### 2. Custom RAG with Azure AI Search
- Full control over indexing and retrieval
- Use azure-search-openai-demo as reference
- Implement your own chunking and grounding

### 3. Semantic Kernel Memory
- Integrated with SK applications
- Supports multiple vector stores
- Good for .NET/Python apps

## When Helping Users

1. **Assess complexity needs** - Simple? Use On Your Data. Complex? Custom RAG.
2. **Start with reference implementations** - Don't build from scratch
3. **Evaluate retrieval quality** - Measure before optimizing
4. **Consider hybrid search** - Usually better than pure vector

## Common Issues

| Problem | Likely Cause | Solution |
|---------|--------------|----------|
| Irrelevant results | Poor chunking | Try different chunk sizes |
| Missing results | Pure vector search | Add hybrid/keyword search |
| Slow queries | Large index, no filters | Add metadata filters |
| Hallucinations | Poor grounding prompt | Explicit "use only provided context" |

## Resources
- Full guide: `docs/skills/skill-3-rag.md`
- [azure-search-openai-demo](https://github.com/Azure-Samples/azure-search-openai-demo) ⭐
- [RAG Architecture Guide](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-solution-design-and-evaluation-guide)
