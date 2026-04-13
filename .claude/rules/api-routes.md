---
paths:
  - "app/api/**"
  - "app/models/**"
---

# API Route Rules

- All routes must be versioned under `/api/v1/`
- Request/response models must use Pydantic v2 with strict typing
- SearchFilters fields are ALL optional - never add required filter fields
- Endpoint handlers should be thin - delegate business logic to services
- Use FastAPI dependency injection for service instances
- All responses must include proper HTTP status codes and error models
- Search endpoint must log every query via QueryLoggingService
