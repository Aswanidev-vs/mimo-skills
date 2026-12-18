---
name: commit-message
description: Writes git release artifacts from the current repo state — a Conventional Commits message to msg.txt, a PR title plus structured markdown description to PR.md, and a structured tag annotation message to tagmsg.txt. Use when the user invokes /commit-message, or asks for a commit message, a PR description or PR title, PR.md, a tag message, tagmsg.txt, or release notes for a tag. Never commits, tags, pushes, or opens the PR — it only writes the files.
---

# Commit Message

One skill, three sibling artifacts, all written to the repository root and none
applied:

| Artifact     | File        | Produced by                |
|--------------|-------------|----------------------------|
| Commit message | `msg.txt`  | [Commit message](#artifact-1-commit-message--msgtxt) |
| PR title + description | `PR.md` | [PR](#artifact-2-pr-title--description--prmd) |
| Tag annotation message | `tagmsg.txt` | [Tag message](#artifact-3-tag-message--tagmsgtxt) |

Committing, tagging, pushing and opening the PR stay the user's verb. Never run
`git commit`, `git tag`, `git push`, or `gh pr create`.

## Step 0: Ask which artifact to produce

Ask the user with the `question` tool (`multiple: true`) unless the mode is
already explicit:

- **Ask** on a bare `/commit-message`, or when the request does not name an
  artifact. Options, in this order:
  1. `Commit message → msg.txt (Recommended)` — the Conventional Commits message
  2. `PR title + description → PR.md`
  3. `Tag message → tagmsg.txt`
  4. `All three`
- **Skip asking** when the mode is named: `/commit-message commit`,
  `/commit-message pr`, `/commit-message tag`, `/commit-message all`, or an
  unambiguous ask ("write me a PR description", "tag message for v0.6.2",
  "draft the commit message").

Produce only the artifact(s) chosen — do not quietly write the others.

## Step 1: Gather context (read-only)

Shared by all three artifacts:

- `git rev-parse --show-toplevel` — repository root, where every output file goes.
- `git status --short` — what is staged vs unstaged.
- `git diff --cached --stat` and `git diff --stat` — which files changed.
- `git diff --cached` and `git diff` — the actual changes (focus on staged first).
- `git log -n 10 --oneline` — recent commit style/scope conventions to match.
- `git log -n 1 --format=%B` — the previous message, for `revert` detection.

Plus, per artifact:

- **PR:** `git rev-parse --abbrev-ref HEAD`, the branch's base
  (`git merge-base HEAD origin/main` or `origin/master`, falling back to `main`),
  and `git log <base>..HEAD --oneline`.
- **Tag:** the previous tag (`git describe --tags --abbrev=0`) and its body
  (`git for-each-ref refs/tags/<prev> --format="%(contents)"`).

## Step 2: Classify the change

Pick against the type table in
[references/conventional-commits.md](references/conventional-commits.md): the
single best `<type>`, an optional `<scope>` when the change is localized to one
area, and a breaking-change flag when it removes/renames APIs, changes behavior,
or alters public interfaces. The commit message and the PR title share this
choice, so classify once and reuse it.

## Artifact 1: Commit message → `msg.txt`

The message has exactly two parts: a one-line `<type>(<scope>): <description>`
header, then (blank line) a single consolidated paragraph. Never more than one
body paragraph, never a separate footer block — fold any footer
(`BREAKING CHANGE:`, `Fixes:`, …) into the end of that paragraph.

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

Write it to `msg.txt`: the message and nothing else. No code fence, no Markdown,
no "commit message:" preamble, no `git commit` command, no commentary. Header
line, blank line, single paragraph (omitted entirely for a trivial header-only
message), exactly one trailing newline.

## Artifact 2: PR title + description → `PR.md`

Full template, per-section documentation rules, and a worked example live in
[references/pr-description.md](references/pr-description.md) — read it before
drafting.

Shape: an `# ` H1 carrying the PR title in the same
`<type>(<scope>): <description>` form as the commit header, then structured
Markdown sections (Summary, Changes, Type of change, Testing, Breaking changes
when any, Related issues, Checklist). Every changed file is accounted for, every
section is filled from evidence in the diff or command output, and no section is
left as placeholder text — a section with nothing true to report is omitted
rather than padded.

Global MiMo rules that apply here: use `gh` for GitHub reads
(`gh pr view`, `gh issue view`) rather than hand-rolled API calls, and when the
work references an issue, read its body with `gh issue view <n>` and surface any
still-open task-list item in the PR body instead of claiming the issue complete.

## Artifact 3: Tag message → `tagmsg.txt`

Full rules and a worked example live in
[references/tag-message.md](references/tag-message.md) — read it before drafting.

Shape: **mirror the previous tag's body.** Read it with
`git for-each-ref refs/tags/<prev> --format="%(contents)"` and reproduce its
structure — title line, summary line, section headings and their underline style,
bullet marker, any indented block, closing lines — with the new version and the
new changes substituted. When no previous tag exists, fall back to the generic
template in the reference. Plain text only: no Markdown, no backticks, no emoji,
ASCII hyphens.

The version comes from the user's request ("tag v0.6.2") or from the repo's
manifest; never invent one. Omit the compare link if the remote is not GitHub or
there is no previous tag.

## Output files

All three share the same lifecycle:

- **Path:** the repository root from `git rev-parse --show-toplevel`. Fall back to
  the current working directory only if that command fails (e.g. not a git
  repository) — and say so in the report.
- **Encoding:** UTF-8, LF line endings, exactly one trailing newline.
- **Overwrite** an existing untracked file of the same name — these are scratch
  artifacts owned by this skill, not user content. If `git ls-files <file>` shows
  the file is tracked, stop and warn instead.
- **Verify** each written file with a read-back before reporting success.
- **Do not** stage, commit, or add the files to git, and do not modify any other
  repository file.
- If the diff is empty and there is nothing to write about, say so, write no
  file, and stop.

## Report

One line per artifact: its path, and for `msg.txt` / `PR.md` a single line on the
type/scope choice. Never echo a commit message or a tag message in chat. Report
the command the user needs (`git commit -F msg.txt`,
`git tag -a vX.Y.Z -F tagmsg.txt`, `gh pr create --title … --body-file PR.md`)
only when it is useful.

## Constraints

- Match the repo's existing scope vocabulary and tense from recent commits.
- One logical change per artifact; if the diff mixes unrelated changes, use the
  dominant type and note the others in the report line.
- Never invent issue numbers, IDs, co-authors, PR numbers, versions, or compare
  URLs. Only include what the context actually supports.
- Keep the commit description under ~72 chars; put detail in the body paragraph
  or in `PR.md`, never in a second paragraph.
- Do not print artifact contents in chat — the deliverable is the file.
