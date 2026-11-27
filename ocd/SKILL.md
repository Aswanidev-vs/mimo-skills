---
name: ocd
description: Detail-obsessed finishing pass for code and UI work. Use this before reporting ANY code change, bug fix, feature, or UI as done, and whenever the user mentions polish, quality, review, cleanup, regressions, "feels off", "looks generic", "AI slop", or wants it production-ready. Verifies build/lint/types/tests, audits your own diff for scope creep and convention drift, probes edge cases, and for frontend work audits layout, typography, color, states, accessibility, and copy so the UI does not read as generic AI output. Do not use for planning or exploring options.
---

# OCD: the finishing pass

Obsessive about details, not about endless loops. The goal is output a careful senior engineer and a careful designer would both sign off on, reached in a bounded number of passes.

## When this runs

Run it once, at the end, before saying "done". It does not plan, explore, or gather context. If the task is not yet implemented, finish implementing first.

Skip (state so in the report) when:
- The change is a trivial single-line edit with no logic change.
- No files changed (pure Q&A/explanation).
- The user asked for a draft/WIP explicitly.

If there is no git repository or no diff, verify by reading the changed files directly and state that in the report.

## The pass

Do these in order. Skip a step only when it clearly does not apply, and say so in the report.

1. **Re-anchor.** Restate the task and its acceptance criteria in one line. List the files you touched. Anything outside the task is a candidate to revert.
2. **Run the machine checks.** Find the real commands (package.json scripts, Makefile, pyproject, CI config). Run build, lint, typecheck, and the tests relevant to the change. If no checks exist, run the changed code path by hand. Never claim something passes without having run it. If a check is flaky, re-run once; if still flaky, report it rather than retrying.
3. **Review your own diff.** Read `git diff` as a hostile reviewer:
   - unrelated or drive-by changes
   - unused imports, dead code, commented-out blocks, leftover logs/TODOs you added
   - new abstractions, files, or options nobody asked for
   - comments that restate the code
   - names or patterns that differ from neighboring code
4. **Match conventions.** Compare with sibling files: naming, layout, error handling, import style, test style. Follow the project, not your preferences. If the project has a design system or component library, use it.
5. **Break it.** Pick the 3-4 probes that fit this change from `references/edge-cases.md` and actually try them (run them or trace them), not just think about them.
6. **If any UI changed, run the frontend audit.** Read `references/frontend.md` and work through it. This is mandatory for anything a user will see.
7. **Check the companions.** Tests added or updated for new behavior? Types, docs, config, and examples updated? Migrations or env vars mentioned?
8. **Report** using the template at the bottom.

## Boundaries (so it does not become a loop)

- **Max 2 fix-and-recheck passes.** After that, report what remains instead of continuing.
- **Triage findings:** `blocker` (broken, unsafe, wrong) and `should-fix` (clear defect or convention break) get fixed. `note` items are listed, not fixed.
- **Do not restyle or refactor code you did not touch**, even if it is ugly. Mention it at most once.
- **Do not invent problems** to look thorough. A clean result is a valid result.
- **Do not add features** during review. Missing scope is a note, not a fix.
- Minimalism rules (smallest diff, delete dead code, comments explain why, no unrequested docs/shims, inline single-use vars) are shared with the `optimize-code` skill — follow them, don't restate them.

## Where to handle failures

Handle failures at **system boundaries**: user input, network, disk, external APIs, parsing, permissions. Trust internal code and typed internal calls; do not guard against states that cannot happen. When both rules seem to conflict, this one wins.

## Output template

Keep the final message short and honest.

```
Changed: <one or two lines, files and behavior>

Verified:
- <command> -> <result>
- <command> -> <result>
- Edge cases tried: <list>
- UI audit: <done / not applicable>

Not verified / follow-ups:
- <anything you could not run, assumptions made, notes left for the user>
```

If a check could not be run (no tests, no browser, missing credentials), say that plainly. Never imply verification that did not happen.
file_path">
C:\Users\LENOVO\.local\share\mimocode\skills\ocd\SKILL.md