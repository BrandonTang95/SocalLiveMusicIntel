# CLAUDE.md

Working agreement for AI-assisted development on this repo.
Read `PROJECT_BRIEF.md` first — it is the spec. This file is how we work.

## Context

Solo portfolio project by a recent CS graduate targeting entry-level data
analyst roles. The repo is a public hiring artifact as much as it is a working
pipeline. Code quality, commit history, and documentation are all part of the
deliverable.

## Non-negotiables

**Accuracy over polish.** Every number that appears in the README, dashboard,
or memo must trace to a query in this repo. Do not write illustrative figures,
placeholder metrics, or "e.g. 40% increase" filler into any user-facing
document. If a number isn't computed yet, leave the slot empty and flag it.

**No fabricated capability claims.** Documentation describes what the code
actually does today. Not what it will do, not what it could do.

**Secrets never enter the repo.** API keys come from environment variables
only. If you find a key in tracked code, stop and say so immediately.

**Raw data is immutable.** Ingest writes API responses unmodified. All parsing,
typing, and cleaning happens in dbt staging. Never "fix" data at ingest time.

**Do not use Spotify audio-features or audio-analysis.** Deprecated November
2024, returns 403 for new apps. If you're about to suggest it, don't.

## Division of labor

I write, you review:
- Partition / recursive splitting logic
- Fact and dimension grain decisions
- The analysis SQL answering O1–O4
- Anything that goes in the memo

You write, I review:
- HTTP client, retry, backoff, throttling
- File I/O, compression, path handling
- dbt boilerplate and schema.yml scaffolding
- pytest tests
- CI workflow YAML

If I ask you to write something in the first list, push back and ask me to draft
it first. I need to be able to explain every design decision in an interview.

## Conventions

- Python 3.11, dependencies via `uv`, linted with `ruff`
- `snake_case` throughout, including all SQL column names
- Type hints on all function signatures
- dbt models: `stg_<source>__<entity>`, `dim_<entity>`, `fct_<event>`
- Every dbt model gets a description and column-level docs in `schema.yml`
- Timestamps stored UTC, converted to `America/Los_Angeles` in marts only

## Commits

Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`, `chore:`).
Small and scoped — the commit history is visible to recruiters and should read
like deliberate work, not a single 4,000-line "initial commit."

Automated ingestion commits use `chore(data): ingest YYYY-MM-DD` so they're
visually distinct from authored work.

## When you're uncertain

Ask. Do not invent an API field name, a Ticketmaster market ID, or a dbt macro
signature. Check the actual response payload or the docs. A wrong guess that
looks plausible costs more time than a question.

## Definition of done for any task

- [ ] Runs locally end to end
- [ ] Has at least one test if it contains logic
- [ ] Passes `ruff check`
- [ ] Docstring or model description explaining *why*, not just what
- [ ] No secrets, no hardcoded paths, no committed `.duckdb` file
