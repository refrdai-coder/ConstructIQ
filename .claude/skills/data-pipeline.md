---
name: data-pipeline
description: "Run the full data ingestion pipeline - fetch, normalize, embed, index"
---

# Data Pipeline Skill

Full pipeline execution:

1. **Fetch raw data**: `python scripts/load_data.py`
   - Downloads CSV from Austin Open Data Portal
   - Saves to `data/raw/`

2. **Normalize**: `python scripts/process_data.py`
   - Transforms raw fields to structured JSON (schema v1)
   - Saves to `data/processed/`

3. **Embed & Index**: `python scripts/create_embeddings.py`
   - Generates OpenAI embeddings (text-embedding-3-small, 1536 dims)
   - Upserts to Pinecone serverless index (austin-permits)
   - Processes in batches of 100

4. **Verify**: `python scripts/test_api.py`
   - Health check
   - Test search query

5. **Monitor**: Check `logs/search_queries.jsonl` for query analytics
