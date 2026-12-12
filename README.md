# findmypredoc

Find My Predoc scrapes pre-doctoral research-assistant ("predoc") job listings from
aggregator sources (NBER, Econ Job Market, PREDOC.org), reads each posting (web page, PDF,
DOCX, or Google Drive file), and uses the Anthropic API to extract structured fields such as
institution, application deadlines, and requirements. A daily job upserts the results into a
Postgres database, which a read-only API serves to a filterable web frontend.

## Recent postings

<!-- RECENT_POSTINGS:START -->
- **Massachusetts Institute of Technology** — [Pre-doctoral Researcher - Technical Associate I](https://bit.ly/3XEbS19)
- **Massachusetts Institute of Technology, Sloan School of Management** — [Pre-doctoral Researcher - Technical Associate](https://bit.ly/3Xs5DgY)
- **Massachusetts Institute of Technology** — [Technical Associate 1 - Computer Science](https://bit.ly/4AHRTNM)
- **Harvard University** — [Pre-Doctoral Fellowship in Economic History and Quantitative Methods](https://academicpositions.harvard.edu/postings/17181)
- **Harvard University** — [Pre-Doctoral Fellow in Urban and Housing Economics](https://academicpositions.harvard.edu/postings/17169)
<!-- RECENT_POSTINGS:END -->

<!-- LAST_RAN:START -->
Last ran: 2026-12-12 05:54 UTC
<!-- LAST_RAN:END -->

*(Updated automatically by the daily ingestion job — see `.github/workflows/ingest.yml`.)*

## Structure

- **`findmypredoc/`** — the Python scraping/extraction package (sources + read/extract pipeline).
- **`experiments/`** — scratch scripts that exercise `findmypredoc` end-to-end against live data.
- **`service/`** — the daily ingestion job that refreshes the database.
- **`api/`** — a read-only FastAPI service over the database.
- **`app/`** — the Next.js frontend.

See `CLAUDE.md` and each subdirectory's own `README.md` for setup and implementation details.
