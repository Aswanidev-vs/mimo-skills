# PR Title + Description Reference

The PR artifact is one file, `PR.md`, at the repository root: a Markdown document
whose first line is the PR title and whose sections are the PR body. The user
copies the H1 into the GitHub title field and the rest into the body (or runs
`gh pr create --title "<H1>" --body-file <(tail -n +2 PR.md)`).

Everything in it must be **documented**: every changed file is accounted for,
every section is filled from evidence in the diff or command output, and no
section ships with placeholder text or "TODO".

---

## Template

```markdown
# <type>(<scope>): <pr title>

## Summary

<2-4 sentences: what this PR does and why it was needed.>

## Changes

- **<area>** — <what changed and why> (`<path>`, `<path>`)

## Type of change

`<type>` — <one line on why this type, and why this scope if scoped>

## Breaking changes

<what breaks and the migration path>

## Testing

- `<command run>` — <observed result>

## Related issues

Closes #<n>

## Checklist

- [x] <item>
```

---

## Section rules

| Section | Required | Source of truth | Omit when |
|---|---|---|---|
| H1 title | always | the same `<type>(<scope>): <description>` decision as the commit header | never |
| `## Summary` | always | the diff's intent — what and why, not how | never |
| `## Changes` | always | `git diff --stat` + reading the diff; one bullet per changed area | never |
| `## Type of change` | always | the type table in [conventional-commits.md](conventional-commits.md) | never |
| `## Breaking changes` | when breaking | the diff — removed/renamed APIs, changed behavior, changed public interfaces | when nothing breaks |
| `## Testing` | always | commands actually run in this session and their real output | never — write "Not run" rather than deleting it |
| `## Related issues` | when issue numbers exist in the context | `git log` footers, branch name, `gh issue view` output | when no real issue number is in the context |
| `## Checklist` | always | the session's own evidence | never |

### Title

Same `<type>(<scope>)!: <description>` grammar as the commit header:
lowercase type, optional scope in parentheses, optional `!` for a breaking change,
imperative description, no trailing period, under ~72 chars. For a squash-merged
repo this is also the commit subject, so it must read as a commit header.

### Summary

Prose, not bullets. State the problem the PR solves and the outcome, in the
present tense. Two to four sentences. Do not narrate the implementation.

### Changes

The documentation requirement lives here. Walk `git diff --stat` file by file and
account for every changed file:

- one bullet per logical area, bolded area name, then the *what and why*;
- file paths in backticks in parentheses — every changed file appears in at least
  one bullet, either named individually or covered by a bullet that names it;
- when the diff is large (roughly more than 15 files or 3 areas), split into
  `### <area>` subsections with one bullet per concrete change;
- do not list a file the diff does not touch, and do not describe work that is not
  in the diff.

### Type of change

One line: the chosen type in backticks, an em dash, and the reason. If the diff is
mixed, name the dominant type and say which secondary types are present in the
same line — never add alternative PRs.

### Breaking changes

What breaks, who is affected, and the migration step. Restate the commit's
`BREAKING CHANGE:` text if there is one. Omit the whole section when nothing
breaks — do not write "None".

### Testing

Only what actually happened. Each bullet is a command (or a manual check) and its
observed result. Never claim a test run you did not execute: if nothing was run,
the section is exactly:

```markdown
## Testing

Not run — no test suite covers this path.
```

or, when a suite exists but was not run, say that. This matches the
no-false-verification rule the global rules state.

### Related issues

Issue numbers come only from real context: a footer in a recent commit, the branch
name, or `gh issue view <n>`. Use `Closes #N` for "this PR completes the issue" and
`Refs #N` for related-but-not-closing. Per the global rules, read the issue with
`gh issue view <n>` first; if the issue still has open task-list items (`- [ ]`),
list them in the body as remaining work instead of writing `Closes`. Never invent an
issue number — omit the section when none is referenced.

### Checklist

Fixed items, ticked only where the evidence exists. An item that does not apply is
dropped; an item that is not true stays `- [ ]`.

```markdown
- [ ] Every changed file is accounted for under Changes
- [ ] Tests pass (or Testing states plainly that they were not run)
- [ ] Commit message follows Conventional Commits with the same type/scope as this title
- [ ] No secrets, tokens, or credentials added to the diff
- [ ] Docs or changelog updated when behavior changed
```

---

## Worked example

```markdown
# fix(sync): retry rate-limited requests instead of failing the run

## Summary

A single 429 from AniList aborted the whole sync pass, so a user with a large list
could end up with a half-written vault and no indication why. Requests now back off
and retry on rate-limit responses, and a run only fails after the retries are
exhausted.

## Changes

- **HTTP client** — honour `Retry-After` and retry 429 responses with a capped
  backoff, so a transient throttle no longer kills the run
  (`src/http/client.ts`, `src/http/backoff.ts`)
- **Sync engine** — surface an exhausted retry budget as a run-level error
  instead of swallowing it, so the popup can report what happened
  (`src/sync/engine.ts`)
- **Tests** — cover `Retry-After` parsing, the backoff cap, and the
  exhausted-budget path (`test/http.test.ts`)

## Type of change

`fix` — the change repairs a failure mode in existing sync behavior; `sync` is the
area the repo's recent commits use for this module.

## Testing

- `npm test` — 142 passed, 142 total, 0 failed
- manual: forced a 429 against the stubbed client and confirmed the request is
  retried and the run completes

## Related issues

Closes #88

## Checklist

- [x] Every changed file is accounted for under Changes
- [x] Tests pass (or Testing states plainly that they were not run)
- [x] Commit message follows Conventional Commits with the same type/scope as this title
- [x] No secrets, tokens, or credentials added to the diff
- [ ] Docs or changelog updated when behavior changed
```

---

## Output rules

- Write to `PR.md` at the repository root; markdown, UTF-8, LF, one trailing
  newline.
- The file holds the PR title and body and nothing else — no preamble, no code
  fence around the document, no `gh pr create` command inside it.
- Overwrite an untracked `PR.md`; stop and warn if `git ls-files PR.md` shows it
  is tracked.
- Read it back to verify before reporting; then report the path and one line on the
  type/scope choice — never paste the body into chat.
- Do not run `gh pr create` yourself unless the user asks for that separately.
