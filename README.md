# mimir

mimir is a drop-in proxy that provides a semantic cache for LLM API requests.  
It caches responses based on semantic similarity, reducing latency and API costs for repeated or similar queries.

---

## Features

- Drop-in proxy for LLM APIs
- Semantic similarity-based caching
- Reduced API costs
- Lower latency for repeated or similar prompts
- Containerized deployment support (Docker & Compose)
- Modular Go architecture

---

## How It Works

Instead of caching requests using exact string matches, mimir:

1. Computes embeddings for incoming prompts
2. Searches for semantically similar cached queries
3. Returns a cached response if similarity exceeds a defined threshold
4. Falls back to the upstream LLM API if no suitable match is found

This enables reuse of responses even when prompts are phrased differently but mean the same thing.

---

## Getting Started

Clone the repository:

```bash
git clone https://github.com/<your-username>/mimir.git
cd mimir
