---
paths:
  - "app/services/**"
  - "app/utils/**"
  - "scripts/**"
---

# Data Pipeline Rules

- Raw data goes in `data/raw/`, processed in `data/processed/`
- All normalization MUST go through PermitDataProcessor (schema v1)
- Embedding dimension is 1536 (text-embedding-3-small) - NEVER change
- Pinecone upserts in batches of 100 records max
- Respect OpenAI rate limits: 3500 req/min, 350k tokens/min
- Text blocks for embedding must be 1-4000 chars
- GCS-safe: all temp files cleaned up after processing
- Query log file is append-only JSONL - never truncate or overwrite
