# Mississippi Gaming Law AI Assistant

A Retrieval-Augmented Generation (RAG) system for Mississippi gaming regulations.

## Overview

This project demonstrates the architecture and implementation of an AI-powered legal assistant for Mississippi Gaming Commission regulations. The system provides compliance guidance for casino operations, surveillance requirements, player dispute resolution, and more.

## Architecture

```
User Query → Embedding → Vector Search (ChromaDB) → Context Retrieval → LLM Generation → Response
```

## Tech Stack

- **Frontend:** Streamlit
- **Vector Database:** ChromaDB
- **Embeddings:** Gemini Embedding API
- **LLM:** DeepSeek Chat API
- **Data Sources:**
  - Mississippi Gaming Commission Regulations (Title 13, Part 3)
  - 51 pages of operational rules

## Project Structure

```
ms-gaming-rag-showcase/
├── README.md                 # This file
├── docs/
│   ├── architecture.md       # System architecture details
│   ├── tech-stack.md         # Technology choices and rationale
│   └── screenshots/          # UI screenshots
├── data/
│   └── regulations/          # Sample regulation text (public domain)
└── .gitignore               # Ignore proprietary files
```

## Key Features

- **Compliance Queries:** Ask about surveillance, security, player disputes
- **Source Citations:** Answers reference specific regulation sections
- **U.S. Jurisdiction Focus:** Mississippi Gaming Commission authority
- **Professional UI:** Clean, branded interface

## Screenshots

*See `docs/screenshots/` for UI examples.*

## Status

✅ Complete and deployed

## Disclaimer

This is a demonstration project. Regulations are current through 2021. Mobile sports betting legislation failed in 2026. For actual legal advice, consult a qualified attorney.
