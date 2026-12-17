---
name: commit-message
description: Generate a Conventional Commits message from recent git context (staged/unstaged changes and recent commits) and write it to msg.txt in the repo root instead of printing it. Triggered via /commit-message, or when the user wants a commit message saved to msg.txt, or help writing a commit message that follows the conventional-commits format.
---

# Commit Message

Generate a Conventional Commits message for the current repository state based on
recent commit context. Do not commit anything — write the finished message to
`msg.txt` in the repository root and let the user run `git commit -F msg.txt`
themselves.

The message itself has exactly two parts: a one-line `<type>(<scope>): <description>`
header, then (blank line) a single consolidated paragraph. Never more than one body
paragraph, never a separate footer block — fold any footer (`BREAKING CHANGE:`,
`Fixes:`, …) into the end of that paragraph.

## Workflow

1. **Gather context** (read-only git commands):
   - `git rev-parse --show-toplevel` — repository root, the directory `msg.txt` goes in.
   - `git status --short` — what is staged vs unstaged.
   - `git diff --cached --stat` and `git diff --stat` — which files changed.
   - `git diff --cached` and `git diff` — the actual changes (focus on staged first).
   - `git log -n 10 --oneline` — recent commit style/scope conventions to match.
   - `git log -n 1 --format=%B` — the previous message, for `revert` detection.
2. **Classify** the change against the type table in
   [references/conventional-commits.md](references/conventional-commits.md): pick
   the single best `<type>`, decide a `<scope>` if the change is localized to one
   area, and flag a breaking change when it removes/renames APIs, changes behavior,
   or alters public interfaces.
3. **Draft** the message in the format below.
4. **Write** the drafted message to `msg.txt` in the repository root (see
   [Output file](#output-file)). Do not print the message in the chat.
5. **Report** the file path plus one short line explaining your type/scope choice.
   If the diff is empty and there is nothing to commit, say so, write no file, and
   stop.

## Format

```
<type>(<scope>)!: <description>

<one consolidated paragraph: what and why (and any footer, inline at the end)>
```

- `type` — required, lowercase (see table).
- `scope` — optional noun in parentheses for the affected area; omit if repo-wide.
- `!` — optional, before the colon, marks a breaking change.
- `description` — short, imperative mood, no trailing period.

Rules:

- **Header only if trivial:** `fix(docs): typo in README` needs no paragraph.
- **Exactly one paragraph otherwise.** No blank-line-separated sections, no
  second body paragraph, no separate footer block — one wrapped block of prose,
  lines soft-wrapped ~72.
- **Fold footers inline** (`BREAKING CHANGE: …`, `Fixes: #142`) at the end of
  that paragraph instead of placing them on their own block. For a breaking
  change also keep the `!` marker in the header.
- Explain *why* (and what changed) in the paragraph, not *how*.

## Output file

- **Path:** `msg.txt` at the repository root from `git rev-parse --show-toplevel`.
  Fall back to the current working directory only if that command fails (e.g. not
  a git repository) — and say so in the report.
- **Content:** the message and nothing else. No code fence, no Markdown, no
  "commit message:" preamble, no `git commit` command, no commentary. Header line,
  blank line, single paragraph (omitted entirely for a trivial header-only
  message), exactly one trailing newline, UTF-8, LF line endings.
- **Overwrite** an existing untracked `msg.txt` — it is a scratch artifact owned by
  this skill, not user content. If `git ls-files msg.txt` shows the file is tracked,
  stop and warn instead.
- After writing, verify the file with a read-back before reporting success.
- Report in chat: the path, one line on the type/scope choice, and (only if useful)
  the command `git commit -F msg.txt`. Never echo the message itself.
- For a mixed diff, note the additional types in the one report line rather than
  pasting alternative messages.

## Constraints

- Match the repo's existing scope vocabulary and tense from recent commits.
- One logical change per message; if the diff mixes unrelated changes, propose the
  dominant type and note the others.
- Never invent issue numbers, IDs, or co-authors. Only include footers the context
  actually supports.
- Keep the description under ~72 chars; put detail in the single paragraph, not
  the header, and never split it into multiple paragraphs.
- Do not stage, commit, or add `msg.txt` to git yourself, and do not modify any
  other repository file.
