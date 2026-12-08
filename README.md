# findmypredoc

Find My Predoc scrapes pre-doctoral research-assistant ("predoc") job listings from
aggregator sources (NBER, Econ Job Market, PREDOC.org), reads each posting (web page, PDF,
DOCX, or Google Drive file), and uses the Anthropic API to extract structured fields such as
institution, application deadlines, and requirements. A daily job upserts the results into a
Postgres database, which a read-only API serves to a filterable web frontend.

## Recent postings

<!-- RECENT_POSTINGS:START -->
- **London School of Economics and Political Science** — [Research Assistant](https://bit.ly/4lsIvZy)
- **The University of Texas at Austin** — [Predoctoral Fellow](https://bit.ly/4Bo6DBv)
- **Harvard University** — [Research Associate, Laboratory for Innovation Science at Harvard, Division of Research and Faculty Development](https://bit.ly/4zS7EjR)
- **Northwestern University** — [Pre-Doctoral Fellow in Economics Research](https://bit.ly/4Apqgck)
- **Harvard University, Graduate School of Education** — [Pre-doctoral Fellow](https://bit.ly/4tpiWuh)
<!-- RECENT_POSTINGS:END -->

<!-- LAST_RAN:START -->
Last ran: 2026-12-08 02:01 UTC
<!-- LAST_RAN:END -->

*(Updated automatically by the daily ingestion job — see `.github/workflows/ingest.yml`.)*

## Structure

- **`findmypredoc/`** — the Python scraping/extraction package (sources + read/extract pipeline).
- **`experiments/`** — scratch scripts that exercise `findmypredoc` end-to-end against live data.
- **`service/`** — the daily ingestion job that refreshes the database.
- **`api/`** — a read-only FastAPI service over the database.
- **`app/`** — the Next.js frontend.

See `CLAUDE.md` and each subdirectory's own `README.md` for setup and implementation details.
