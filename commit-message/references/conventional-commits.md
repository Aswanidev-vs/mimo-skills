# Conventional Commits Cheatsheet

## Format

```
<type>(<scope>)!: <description>

<one consolidated paragraph: what and why (and any footer, inline at the end)>
```

Output is always just the header, plus at most one paragraph. Never a multi-paragraph body or a separate footer block.

- `type` — required, lowercase
- `scope` — optional, noun in parentheses describing the section affected
- `!` — optional, indicates a breaking change
- `description` — short summary, imperative mood, no trailing period

---

## Types

| Type       | Use for                                                        |
|------------|-----------------------------------------------------------------|
| `feat`     | A new feature                                                   |
| `fix`      | A bug fix                                                        |
| `docs`     | Documentation only changes                                      |
| `style`    | Formatting, whitespace, semicolons — no code logic change       |
| `refactor` | Code change that neither fixes a bug nor adds a feature          |
| `perf`     | Performance improvement                                          |
| `test`     | Adding or correcting tests                                       |
| `build`    | Build system or external dependencies (npm, uv, docker, etc.)   |
| `ci`       | CI configuration/scripts (GitHub Actions, etc.)                 |
| `chore`    | Routine tasks, no production code change                        |
| `revert`   | Reverts a previous commit                                        |

---

## Examples

```
feat: add dark mode toggle
fix(auth): correct token refresh race condition
docs: update README install steps
style: reformat with prettier
refactor(parser): extract token validation into helper
perf(query): cache repeated DB lookups
test(api): add coverage for 404 responses
build(deps): bump uv to 0.5.2
ci: add release workflow for tagged builds
chore: remove unused imports
revert: revert "feat: add dark mode toggle"
```

---

## Breaking Changes

Two ways to mark a breaking change (can combine both):

**1. `!` after type/scope:**
```
feat(api)!: remove deprecated /v1/users endpoint
```

**2. `BREAKING CHANGE:` (inline, at the end of the one paragraph):**
```
feat(api): change response shape for /users

Response shape for `/users` changed, so clients must be updated before
deploying. BREAKING CHANGE: `id` is now a string (UUID) instead of an integer.
```

---

## Body (one consolidated paragraph)

Explain *what* and *why*, not *how*, in a single paragraph after a blank line.
Fold any footers (`Fixes: #…`, `Reviewed-by: …`, `BREAKING CHANGE: …`) inline at
the end of that paragraph — never a second paragraph or a separate footer block.

```
fix(cli): handle missing config file gracefully

Previously the CLI crashed with an unhandled exception when config.toml was
absent; it now falls back to defaults and warns instead. Fixes: #142
```

---

## Scope Tips

- Keep scopes short and consistent across the repo (e.g. `api`, `cli`, `ui`, `db`).
- Omit scope if the change is repo-wide or scope isn't meaningful.

---

## Why It Matters

- Enables automatic **semantic versioning**:
  - `fix` → PATCH
  - `feat` → MINOR
  - `BREAKING CHANGE` / `!` → MAJOR
- Enables **auto-generated changelogs** (e.g. via `semantic-release`, `commitizen`, `git-cliff`).
- Makes `git log` skimmable and searchable by type/scope.

---

## Quick Reference (one-liners)

```
feat:     new feature
fix:      bug fix
docs:     docs only
style:    formatting, no logic change
refactor: code change, no fix/feature
perf:     performance improvement
test:     tests
build:    build system / deps
ci:       CI config
chore:    misc, no prod code change
revert:   revert a commit
!         breaking change marker
```
