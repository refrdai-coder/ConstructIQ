# ConstructIQ - Claude Code Project Context

## Project Overview
Semantic search API for Austin building permits. Natural language queries against a comprehensive permit database using OpenAI embeddings and Pinecone vector search. FastAPI backend with full data ingestion pipeline.

## Architecture
- **API Framework**: FastAPI with versioned routes (`/api/v1/`)
- **Search**: OpenAI text-embedding-3-small (1536 dims) -> Pinecone serverless (cosine)
- **Data Pipeline**: Austin Open Data Portal (CSV) -> normalize -> embed -> index
- **Logging**: JSONL-based query logging for analytics

## Project Structure
```
app/
  main.py              - FastAPI app factory, CORS, router registration
  config.py            - Pydantic v2 Settings class, env-based config
  api_config/          - API version constants (v1)
  models/
    search.py          - SearchRequest, SearchResponse, SearchResult, SearchFilters
    common.py          - HealthResponse, ErrorResponse
  api/
    search.py          - POST /api/v1/search endpoint
    health.py          - GET /health, GET /
    logs.py            - GET /api/v1/logs/recent
  services/
    permit.py          - PermitService: main orchestrator
    embedding.py       - EmbeddingService: OpenAI API integration
    vector_db.py       - VectorDatabaseService: Pinecone operations
    logging_service.py - QueryLoggingService: JSONL query logging
  utils/
    data_processor.py  - PermitDataProcessor: data normalization (schema v1)
scripts/
  load_data.py         - Fetch raw data from Austin API
  process_data.py      - Normalize raw data
  create_embeddings.py - Generate embeddings & index in Pinecone
  example_search.py    - Search demonstration
  test_api.py          - API testing
```

## Key Conventions
- **Code style**: Black (120 char), Flake8, isort (black-compatible), MyPy strict
- **Models**: Pydantic v2 with strict validation
- **Services**: Dependency injection via FastAPI `Depends()`
- **Config**: All settings from environment variables via `.env`
- **Logging**: Structured JSONL to `logs/search_queries.jsonl`
- **Data schema**: Versioned (v1) with migration infrastructure in data_processor.py

## Tech Stack
- Python 3.11+, FastAPI, Uvicorn
- OpenAI API (text-embedding-3-small, 1536 dimensions)
- Pinecone serverless (AWS us-east-1, cosine metric)
- Pydantic v2, python-dotenv
- Docker + docker-compose for deployment
- GitHub Actions CI (flake8 linting)
- Pre-commit hooks (Black, trailing-whitespace, YAML check)

## API Endpoints
- `POST /api/v1/search` - Semantic search with optional filters (90+ fields)
- `GET /api/v1/logs/recent` - Recent query logs (limit 25-100)
- `GET /health` - Health check (OpenAI + Pinecone status)
- `GET /` - API metadata
- `GET /docs` - Auto-generated OpenAPI docs

## Build & Run
```bash
# Install
pip install -r requirements.txt
cp .env.example .env  # Add OPENAI_API_KEY, PINECONE_API_KEY

# Data pipeline
python scripts/load_data.py
python scripts/process_data.py
python scripts/create_embeddings.py

# Run API
python run.py
# or: uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
# or: docker-compose up -d

# Code quality
make lint     # flake8
make format   # black
make test     # pytest
```

## Important Rules
- SearchFilters has 90+ optional fields - never make them required
- Pinecone index name: `austin-permits` (configured via env)
- Embedding dimension MUST be 1536 (text-embedding-3-small) - do not change
- Rate limiting: respect OpenAI limits (3500 req/min, 350k tokens/min)
- All data processing must go through PermitDataProcessor for schema consistency
- Query logging is append-only JSONL - never overwrite the log file
- CORS allows all origins by default - restrict in production
