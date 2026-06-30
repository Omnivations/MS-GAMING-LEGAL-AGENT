# System Architecture

## Overview

The Mississippi Gaming Law AI Assistant uses a Retrieval-Augmented Generation (RAG) pipeline to provide compliance guidance for gaming operations.

## Data Flow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   User      │────▶│   Streamlit │────▶│   ChromaDB  │
│   Query     │     │   Frontend  │     │   Vector DB │
└─────────────┘     └─────────────┘     └──────┬──────┘
                                                │
                                                ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Formatted │◀────│   DeepSeek  │◀────│   Context   │
│   Response  │     │   LLM       │     │   Retrieval │
└─────────────┘     └─────────────┘     └─────────────┘
```

## Components

### 1. Document Ingestion Pipeline

- **Source:** Mississippi Gaming Commission Regulations (Title 13, Part 3)
- **Processing:** Text extraction, chunking (1000 chars with 200 char overlap)
- **Embedding:** Gemini Embedding API (3072 dimensions)
- **Storage:** ChromaDB persistent collection

### 2. Query Pipeline

- **Input:** Natural language question about gaming compliance
- **Embedding:** Same model as ingestion for consistency
- **Retrieval:** Top-5 most relevant chunks via cosine similarity
- **Context Assembly:** Combined chunks form the prompt context

### 3. Generation Pipeline

- **Model:** DeepSeek Chat API
- **Prompt Engineering:** System prompt + context + user query
- **Output:** Structured answer with regulation citations

## Design Decisions

| Decision | Rationale |
|----------|-----------|
| ChromaDB | Lightweight, persistent, no external server needed |
| Gemini Embeddings | High quality, 3072D captures semantic nuance |
| DeepSeek LLM | Cost-effective, fast, good regulatory reasoning |
| Streamlit | Rapid prototyping, clean UI, easy deployment |

## Regulatory Coverage

| Area | Regulations |
|------|-------------|
| Surveillance | Camera requirements, monitoring standards |
| Player Disputes | Complaint handling, escalation procedures |
| Problem Gambling | Self-exclusion protocols |
| Security | Staffing requirements, access control |
| Gaming Devices | Technical standards, testing protocols |
| Sports Wagering | In-person betting requirements |

## Scaling Considerations

- **Current:** Single-node ChromaDB, suitable for <10K documents
- **Future:** Migrate to Pinecone/Weaviate for production scale
- **Updates:** Track regulatory changes via Mississippi Gaming Commission
