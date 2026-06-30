# Technology Stack

## Core Technologies

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | Streamlit | Web UI for user interaction |
| **Vector DB** | ChromaDB | Document storage and similarity search |
| **Embeddings** | Gemini API | Text vectorization (3072 dimensions) |
| **LLM** | DeepSeek API | Natural language generation |
| **Language** | Python 3.12 | Backend logic |

## Dependencies

```
streamlit>=1.28.0
chromadb>=0.4.0
openai>=1.0.0
google-generativeai>=0.3.0
python-dotenv>=1.0.0
```

## Infrastructure

- **Deployment:** Google Cloud Platform (GCP) VM
- **OS:** Ubuntu 22.04 LTS
- **Network:** Firewall rules for ports 8501 (PH RAG), 8502 (MS RAG)
- **Domain:** danieledwardwilson.com (portfolio)

## Data Sources

| Source | Type | Volume |
|--------|------|--------|
| MS Gaming Commission Regs | Regulations | 51 pages |
| Title 13, Part 3 | Administrative Code | ~194 chunks |

## Security

- API keys stored as environment variables
- No hardcoded credentials in repository
- ChromaDB file permissions restricted

## Cost Analysis

| Component | Cost per 1K queries |
|-----------|---------------------|
| Gemini Embeddings | ~$0.10 |
| DeepSeek Generation | ~$0.02 |
| GCP VM (e2-medium) | ~$25/month |

## Future Improvements

- [ ] Add Mississippi Gaming Control Act statute
- [ ] Track 2026+ regulatory changes
- [ ] Add case law interpretations
- [ ] Multi-state gaming law expansion
- [ ] Casino operator-specific compliance modules
