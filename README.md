# Lander — data platform

I built Lander because I wanted to understand the job market from the actual job postings, not just a few job boards or reports.

This is the backend for [Lander](https://www.landerjob.com). The web and mobile apps live in a separate repository.

[![Verify](https://github.com/lukejones3/job-market-analytics/actions/workflows/verify.yml/badge.svg)](https://github.com/lukejones3/job-market-analytics/actions/workflows/verify.yml)

## What it does

- Pulls job postings directly from 12 ATS ecosystems, including Greenhouse, Lever, Ashby, Workday and Eightfold.
- Discovers new employers and career sites, validates their feeds, and tracks when postings appear, change or disappear.
- Normalizes salaries, locations, skills, experience levels and company identities.
- Deduplicates listings across sources and publishes a consistent dataset.
- Serves search, market analytics and semantic resume matching through FastAPI.
- Tracks company hiring activity through Company Radar.

I use Python, PostgreSQL, pgvector, dbt, Airflow and FastAPI. The interesting part is making the data trustworthy: a broken crawl should never look like a company stopped hiring. New career-site sources have to pass repeated checks before their listings can enter the public dataset.

## Try it

- [Product](https://www.landerjob.com)
- [Public engineering samples](https://github.com/lukejones3/luke-jones-portfolio/tree/main/samples)

The dataset changes as new ingestion runs publish. I don't hardcode a current job count here.

## Development

Python 3.12. Configure a disposable PostgreSQL instance using [.env.example](.env.example).

```sh
pip install -r requirements-ci.lock
python -m compileall -q python tests airflow
ruff check python tests airflow
pytest
```

For ingestion, deployment, dbt, source coverage and production configuration, see the [detailed operational reference](https://github.com/lukejones3/job-market-analytics/blob/7cefbb12/README.md), [docs](docs/) and [deploy](deploy/).

## License

Source available for inspection and education. Commercial use, redistribution and derivatives require written permission; see [LICENSE](LICENSE). Built by Luke Jones.
