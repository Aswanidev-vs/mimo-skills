# PR Title and Description

## Title

- For a single-change PR, use the Conventional Commits subject form:
  `feat(scope): short description`.
- Keep it ≤70 chars (GitHub truncates in lists); imperative mood; no trailing
  period.
- For a multi-commit PR, title the **overall outcome**, not one commit:
  `feat: add billing dashboard`. If the overall change is breaking, mark it:
  `feat(api)!: replace v1 endpoints`.
- Don't put issue numbers in the title unless repo convention requires it — put
  them in the description.
- For a WIP PR, use GitHub's Draft PR state rather than a `WIP:` title prefix, and
  state what is missing.

## Description template

Omit sections that don't apply. Never leave empty placeholders.

```markdown
## Summary
<1-3 sentences: what changed and why. Link the issue: Closes #N.>

## Changes
- <bullet per meaningful change, grouped by area>

## Breaking changes
- <what breaks and the migration steps, or "None">

## Testing
- <how verified: tests added/updated, manual steps, commands run>

## Screenshots / recordings
<only if UI changed>

## Checklist
- [ ] Tests pass
- [ ] Docs updated
- [ ] No secrets committed
```

## Guidelines

- Lead with "why", then "what". Reviewers skim the Summary first.
- Bullets describe outcomes, not a file-by-file diff. Group by feature or area.
- Call out migrations, env vars, config changes, and rollout/rollback notes
  explicitly.
- Put `Closes #N` / `Fixes #N` / `Resolves #N` (no colon) in the body for
  auto-close on merge; use `Refs #N` for related-but-not-closing links.
- Don't paste the full diff — link to it.
- Keep it scannable: short paragraphs, bullets, code blocks for commands/config.
- For a very large PR, suggest splitting; if it stays, group Changes bullets by
  area and add a Migration section.

## When the user asks for both

Produce both artifacts, clearly labeled, in this order:

```
### Commit message
<full message>

### PR title
<title>

### PR description
<description>
```

If only a PR is requested (no commit message), produce only the PR artifacts.
