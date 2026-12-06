# SHRAMIK

**Evidence-driven labour market intelligence and skill shortage early-warning platform**

SHRAMIK explores how structured labour market data, occupation taxonomies, analytics and machine learning can support skill-gap analysis.

## Project status

Work in progress. The main branch is a project entry point; implementation is distributed across development and feature branches. A stable integrated release has not yet been verified.

## Explore the implementation

| Area | Branch |
| --- | --- |
| Backend foundation, data import scripts, migrations and tests | [develop](https://github.com/vinit-kumar-011/SHRAMIK/tree/develop) |
| Analytics API | [feature/backend-analytics-read-api](https://github.com/vinit-kumar-011/SHRAMIK/tree/feature/backend-analytics-read-api) |
| ML baseline | [feature/ml-series-and-baseline](https://github.com/vinit-kumar-011/SHRAMIK/tree/feature/ml-series-and-baseline) |
| Analytics pipeline | [feature/canonical-ingestion-analytics-v1](https://github.com/vinit-kumar-011/SHRAMIK/tree/feature/canonical-ingestion-analytics-v1) |
| Frontend development | [feature/frontend-unified-app](https://github.com/vinit-kumar-011/SHRAMIK/tree/feature/frontend-unified-app) |

These branches represent development work, not independently verified releases.

## Technical foundation

Python, FastAPI, SQLAlchemy, PostgreSQL and Supabase.

## Documentation

- [System architecture](https://github.com/vinit-kumar-011/SHRAMIK/blob/develop/docs/architecture/SHRAMIK_ARCHITECTURE.md)
- [API contracts](https://github.com/vinit-kumar-011/SHRAMIK/blob/develop/docs/api/SHRAMIK_API_CONTRACTS.md)
- [Database schema](https://github.com/vinit-kumar-011/SHRAMIK/blob/develop/docs/database/SHRAMIK_DATABASE_SCHEMA.md)
- [ML output contract](https://github.com/vinit-kumar-011/SHRAMIK/blob/develop/docs/methodology/SHRAMIK_ML_OUTPUT_CONTRACT.md)
- [Backend setup](https://github.com/vinit-kumar-011/SHRAMIK/blob/develop/backend/README.md)

## Next milestones

- Reconcile and validate feature branches.
- Verify data provenance, analytics outputs and integration tests.
- Prepare a reproducible demonstration and stable release.
