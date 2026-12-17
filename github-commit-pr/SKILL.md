---
name: github-commit-pr
description: Generate a Conventional Commits message from the repository's real diff and recent history, plus a PR title and description when asked. Writes the message to msg.txt in the repo root when the user wants a file, otherwise prints it; stages or commits only if explicitly asked. Triggered by "write a commit message", "commit message", "save the commit message to msg.txt", "PR title", "PR description", "pull request description", or "summarize changes for GitHub". Do NOT use for general git commands, branching, or rebasing.
---

# GitHub Commit Message & PR Title/Description

Draft from what the repository actually contains. Never invent an issue number, a
SHA, a co-author, or a change that is not in the diff.

Spec: [references/conventional-commits.md](references/conventional-commits.md) —
rules marked **(spec)** there are required by Conventional Commits 1.0.0, rules
marked **(convention)** are Angular / `@commitlint/config-conventional` house
style. Never present a convention as a spec requirement.

## Workflow

1. **Gather** the change set (Step 1) and read the repo's own conventions.
2. **Decide the output mode** — chat, or `msg.txt` (see Output modes).
3. **Draft** the message (Format below; type table and examples in the reference).
4. **Deliver** it — print or write, and verify. Then **report** (see Reporting).
5. **PR artifacts** only if the user asked for a PR.
6. **Commit** only if the user asked for a commit.

## Step 1: Gather the change set

Read-only git commands unless the user asked for a commit:

- `git rev-parse --show-toplevel` — repository root, where `msg.txt` goes.
- `git status --short`, `git diff --cached --stat`, `git diff --stat`.
- `git diff --cached` and `git diff` — the actual changes (staged first).
- `git log -n 20 --oneline` — scope vocabulary and tense to match.
- `git log -n 1 --format=%B` — previous full message, for `revert` detection.
- For a PR: `git log <base>..HEAD --oneline`.

While reading, note breaking changes, new dependencies, config/env changes,
migrations, and the affected areas.

Check for a local convention that overrides the defaults here: `CONTRIBUTING.md`,
`AGENTS.md`, `commitlint.config.*`, `.husky/commit-msg`.

If the diff is empty and there is nothing to commit, say so, write no file, and
stop. If the user pasted a diff or described the change, use that instead.

## Format

```
<type>[optional scope][!]: <description>

[optional body]

[optional footers]
```

- `type` — required, lowercase. `feat` MUST be used for a new feature, `fix` MUST
  be used for a bug fix. Other types (`build`, `chore`, `ci`, `docs`, `perf`,
  `refactor`, `revert`, `style`, `test`) carry no implicit SemVer meaning.
- `scope` — optional noun in parentheses naming the affected area; omit if
  repo-wide.
- `description` — imperative mood, no trailing period, ≤72 chars; a **required
  terminal colon and space** precedes it.
- Body — free-form, may be several paragraphs, MUST start one blank line after
  the description. Explain *why* and *what*, not *how*.
- Footers — one blank line after the body, one per line, in trailer form.
  Tokens use `-` for whitespace (`Co-authored-by`); `BREAKING CHANGE` keeps its
  space; `BREAKING-CHANGE` is synonymous. Wrap prose at ~72–100 chars.

**Breaking changes (spec):** mark with `!` immediately before the colon, or a
`BREAKING CHANGE: <description>` footer, or both. Valid on a commit of any type.
SemVer: `fix:` → PATCH, `feat:` → MINOR, `!` or `BREAKING CHANGE:` → MAJOR.

**GitHub closing keywords:** write `Closes #412` / `Fixes #412` / `Resolves #412`
with **no colon** — that is the form GitHub honors to auto-close on merge. The
colon form `Fixes: #412` is a valid trailer but does **not** auto-close. Use
`Refs #412` for related-but-not-closing links.

Types table, worked examples, footer grammar, scope tips: see
[references/conventional-commits.md](references/conventional-commits.md).

## Output modes

### Chat (default)

Print the message in a labeled block:

```
### Commit message
<full message>
```

Never print alternative messages for a mixed diff — pick the dominant type and
name the others in one line.

### msg.txt (when the user asks for a file)

Triggered by "save the commit message", "write it to msg.txt", or an explicit
path. This mode is file output, not chat output.

- **Path:** `msg.txt` at the root from `git rev-parse --show-toplevel`. Fall back
  to the current directory only if that fails (not a git repo) — and say so.
- **Content:** the message and nothing else. No code fence, no Markdown, no
  "commit message:" preamble, no `git commit` command, no commentary. One
  trailing newline, UTF-8, LF line endings.
- **Overwrite** an existing untracked `msg.txt` — it is a scratch artifact owned
  by this skill. If `git ls-files msg.txt` shows it is **tracked**, stop and warn
  instead.
- **Read it back** to verify before reporting success.
- **Do not echo the message** in chat. Report the path, one line on the type and
  scope choice, and (only if useful) `git commit -F msg.txt`.

## PR title and description

When the user asked for a PR (or for both), read
[references/pr-title-and-description.md](references/pr-title-and-description.md)
and follow it: title from the Conventional Commits subject form, description from
the Summary / Changes / Breaking changes / Testing / Checklist template. Title
the overall outcome for a multi-commit PR, not one commit. Omit sections that do
not apply; never leave empty placeholders.

## Committing (only when asked)

Committing is a state change — confirm first unless the user already asked for it
this turn.

1. Stage **only** the files identified in Step 1, by path. Never `git add -A` or
   `git add .`. Run `git status` first to see what else is dirty.
2. Commit with a heredoc so multi-line bodies and footers survive verbatim:
   ```bash
   git commit -m "$(cat <<'EOF'
   <full commit message>
   EOF
   )"
   ```
3. Verify with `git status` and `git log -1 --stat`, then report the hash and
   subject.
4. If a `commit-msg` hook rejects the message, read the error, fix the message,
   and commit again. Never bypass with `--no-verify`.

Never push, and never create the PR, unless the user explicitly asked.

## Reporting

One short message in chat: the path or the printed message, one line on the
type/scope choice, and for a mixed diff the additional types you folded in. If
the change set is ambiguous or too large, ask one question before drafting.

## Constraints

- One logical change per message. If the diff mixes unrelated changes, draft the
  dominant one and recommend splitting; never merge them into one vague message.
- Match the repo's scope vocabulary and tense from recent commits, and its own
  type list when `commitlint.config.*` or `CONTRIBUTING.md` defines one.
- Do not stage, commit, or add `msg.txt` to git unless asked, and do not modify
  any other repository file.
