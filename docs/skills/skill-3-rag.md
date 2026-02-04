# Skill 3: RAG (Retrieval Augmented Generation)

Understanding RAG architecture end-to-end: document ingestion, chunking, embedding, vector stores, retrieval strategies (vector, keyword, hybrid), and prompt grounding.

## Essential Reading

- **[RAG and Generative AI — Azure AI Search](https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview)** — The definitive Azure overview of RAG: classic RAG vs. agentic retrieval, chunking strategies, hybrid search, semantic ranking, and security filtering.
- **[Design and Develop a RAG Solution — Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-solution-design-and-evaluation-guide)** — In-depth architecture guide covering the full RAG pipeline: data preparation, chunking strategies, embedding model selection, search index design, retrieval evaluation, and LLM evaluation metrics.

## GitHub Repos — Reference Implementations

- **[Azure-Samples/azure-search-openai-demo](https://github.com/Azure-Samples/azure-search-openai-demo)** ⭐ — *The* reference RAG implementation. Python backend with Azure AI Search + Azure OpenAI. Includes sample data, chat UI, streaming, citations, multimodal support, and On Your Data integration. Also available in [.NET](https://github.com/Azure-Samples/azure-search-openai-demo-csharp), [Java](https://github.com/Azure-Samples/azure-search-openai-demo-java), and [JavaScript](https://github.com/Azure-Samples/azure-search-openai-demo-javascript).
- **[Azure-Samples/azure-search-classic-rag](https://github.com/Azure-Samples/azure-search-classic-rag)** — Stripped-down classic RAG: indexing pipeline (load → chunk → embed → ingest), retrieval, semantic ranking, and scoring profiles. Great for understanding the fundamentals without the UI complexity.
- **[Azure-Samples/rag-with-azure-ai-search-notebooks](https://github.com/Azure-Samples/rag-with-azure-ai-search-notebooks)** — Jupyter notebooks walking through vector embeddings, Azure AI Search, hybrid search, image search, RAG queries, and RAG evaluation. Includes video recordings.
- **[Tutorial: RAG with Azure Cosmos DB and .NET](https://learn.microsoft.com/en-us/dotnet/ai/tutorials/tutorial-ai-vector-search)** — C#/.NET tutorial building a recipe search app with vector search, embeddings, and Azure OpenAI.

## GitHub Repos — Learning from Scratch

- **[microsoft/generative-ai-for-beginners — Lesson 15: RAG & Vector Databases](https://github.com/microsoft/generative-ai-for-beginners/blob/main/15-rag-and-vector-databases/README.md)** — Beginner-friendly lesson explaining RAG concepts, embeddings, chunking, vector databases, and a hands-on code example.
- **[pguso/rag-from-scratch](https://github.com/pguso/rag-from-scratch)** — Build RAG from the ground up with no frameworks. Covers embeddings, vector store construction, retrieval strategies, re-ranking, and generation — every function explained.

## Key Concepts to Understand

| Concept | Description |
|---------|-------------|
| **Embeddings** | Numerical representations of text semantics (e.g., `text-embedding-ada-002`, `text-embedding-3-small`) |
| **Vector Search** | Finding similar content by comparing embedding distances (cosine similarity) |
| **Hybrid Search** | Combining keyword (BM25) + vector search for better recall |
| **Semantic Ranking** | AI-powered re-ranking of results based on meaning |
| **Chunking Strategies** | How you split documents matters: fixed-size, semantic, sentence-based |
| **When vectors aren't required** | Azure OpenAI "On Your Data" can do RAG without you managing embeddings directly |

## RAG Pipeline Components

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

## Proficiency Levels

### Beginner
- Understands why RAG is needed (LLM knowledge cutoff, hallucination reduction)
- Can explain the basic RAG flow
- Has deployed azure-search-openai-demo

### Intermediate
- Implements custom chunking strategies
- Configures hybrid search with semantic ranking
- Evaluates retrieval quality with metrics

### Advanced
- Designs multi-index RAG architectures
- Implements agentic RAG with tool use
- Optimizes for latency, cost, and accuracy trade-offs
- Handles security filtering and multi-tenancy
