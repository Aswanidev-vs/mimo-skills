---
name: project-docs
description: Create and maintain a project docs/ folder (PRD, timeline, ARCHITECTURE, DECISIONS, CHANGELOG) with fixed update rules — PRD before code on new projects, proactive timeline entries after each chunk of work, ADRs for significant technical decisions. Use when starting a new project, setting up project documentation, or when a work session or technical decision should be logged. Not for writing READMEs or one-off documents.
---

# Project Docs

Maintain a `docs/` folder in the project root that keeps four concerns separate:
what the project is (`PRD.md`), what happened (`timeline.md`), how it's built
(`ARCHITECTURE.md`), and why significant choices were made (`DECISIONS.md`).
Create files as they become relevant — never scaffold all five by default.

## The files

| File | Purpose | Update cadence |
|------|---------|----------------|
| `docs/PRD.md` | What is being built, why, for whom | Created at project start; revised only on scope changes |
| `docs/timeline.md` | Chronological progress log | Append-only, one entry per session or milestone |
| `docs/ARCHITECTURE.md` | Modules, components, data flow, key design choices | Updated when structure changes — not every commit |
| `docs/DECISIONS.md` | Lightweight ADR log | Append-only, significant decisions only |
| `docs/CHANGELOG.md` | Release notes | Only if the project has releases/versions |

## Bootstrapping

When `docs/` doesn't exist, create only the files the situation calls for:

- **New project** — ask for the PRD basics (what is being built, why, for whom,
  in/out of scope) and write `docs/PRD.md` **before writing any code**. Re-ask
  only what the user hasn't already said. Also create `timeline.md` seeded with
  today's entry; create `DECISIONS.md` and `ARCHITECTURE.md` when their
  triggering events occur, not upfront.
- **Existing project without docs** — create `timeline.md` and log from now on;
  don't backfill history. Retrofit a PRD only if the user asks. Add the others
  as their events occur.
- **Docs already present** — read them before planning work and keep them
  current; don't create parallel files.

## File formats

**PRD.md** — sections in this order: Overview, Goals, Non-Goals, User Stories /
Use Cases, Success Criteria. Non-Goals (explicit out-of-scope items) is
required. When scope changes, revise the PRD and note the change in that day's
timeline entry.

**timeline.md** — append-only, **newest at the bottom**: appending never touches
earlier lines and diffs stay clean. One `## YYYY-MM-DD` heading per work
session or milestone; if a later session lands on the same date, extend that
date's entry instead of adding a duplicate heading. Bullets cover what was done,
decisions made in passing, and blockers hit:

```markdown
## 2025-01-15

- Implemented session persistence for the auth flow
- Chose file-based sessions over Redis for now (no infra provisioned yet)
- Blocked: waiting on staging credentials
```

**ARCHITECTURE.md** — modules/components, how data flows between them, and key
design choices with one-line rationale. Update when the structure changes
(module added/removed, data flow redirected, storage swapped) — not on every
commit. Accurate, not exhaustive.

**DECISIONS.md** — append-only, same newest-at-bottom rule as timeline.
Significant architectural/technical decisions only: library/framework picks,
data storage, structural patterns, external services. Not routine progress.

```markdown
## 2025-01-15 — SQLite as initial datastore

- **Decision:** Use SQLite now, plan a Postgres migration later.
- **Alternatives:** Postgres from day one, MongoDB, flat files.
- **Why:** zero-ops for local dev; schema stays portable via the ORM.
```

**CHANGELOG.md** — Keep a Changelog format: one `## [version]` heading per
release with `Added` / `Changed` / `Fixed` / `Removed` subsections. Create it
only once the project actually cuts a release or version.

## Ongoing behavior

- **After a meaningful chunk of work** — a feature, a fix, a refactor, or the
  end of a session — proactively append a timeline entry without being asked.
  Don't log trivial edits.
- **When a non-trivial technical choice is made or seriously discussed** —
  append a DECISIONS entry, including when the user made the call.
- **Deduplication rule:** routine progress goes in `timeline.md`; decisions
  with alternatives and tradeoffs go in `DECISIONS.md`. A timeline bullet may
  reference a decision ("migrated auth to JWTs — rationale in DECISIONS
  2025-01-15") but the alternatives and reasoning live only in DECISIONS.
- **Never rewrite past timeline or DECISIONS entries.** If a decision is
  superseded, add a new entry that links back to the old one.
