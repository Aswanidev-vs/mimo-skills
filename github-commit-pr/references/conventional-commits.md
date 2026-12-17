# Conventional Commits 1.0.0 — Reference

Spec: [conventionalcommits.org/en/v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/).
Rules marked **(spec)** are required by the specification. Rules marked
**(convention)** come from Angular / `@commitlint/config-conventional` and are
optional house style. Never claim a convention is a spec requirement.

## Format

```
<type>[optional scope][!]: <description>

[optional body]

[optional footer(s)]
```

## Grammar rules

**(spec)**

- The type prefix is mandatory: a noun (`feat`, `fix`, …), then optional scope,
  then optional `!`, then a **required terminal colon and space**.
- `feat` MUST be used when the commit adds a new feature. `fix` MUST be used when
  the commit fixes a bug.
- A description MUST immediately follow the colon and space.
- A body MAY follow, and MUST begin one blank line after the description. It is
  free-form and MAY be any number of newline-separated paragraphs.
- One or more footers MAY follow one blank line after the body.
- A footer MUST be a word token, then either `:<space>` or `<space>#`, then a
  string value (git trailer convention). Both `Refs: #123` and `Refs #123` are
  valid.
- A footer token MUST use `-` in place of whitespace (`Acked-by`, `Co-authored-by`).
  Exception: `BREAKING CHANGE` MAY keep the space.
- A footer value MAY contain spaces and newlines; parsing stops at the next valid
  token/separator pair.
- `BREAKING-CHANGE` (hyphen) MUST be treated as synonymous with `BREAKING CHANGE`.
- Units are NOT case-sensitive, except `BREAKING CHANGE`, which MUST be uppercase.
- Types other than `feat` and `fix` MAY be used, but carry no implicit SemVer
  meaning.

## Breaking changes

**(spec)** Mark with **either** `!` immediately before the colon **or** a
`BREAKING CHANGE: <description>` footer, **or both**.

- If `!` is used, the `BREAKING CHANGE:` footer MAY be omitted — the description
  must then describe the break.
- A breaking change is valid on a commit of **any** type (`refactor(api)!:`).

```
feat(api)!: remove deprecated /v1/users endpoint
```
```
feat: change response shape for /users

Response shape for `/users` changed, so clients must be updated before deploying.

BREAKING CHANGE: `id` is now a string (UUID) instead of an integer.
```

## SemVer mapping

**(spec)**

| Commit | Release |
| --- | --- |
| `fix:` | PATCH |
| `feat:` | MINOR |
| `!` or `BREAKING CHANGE:` footer, any type | MAJOR |

## Types (convention)

Use the repo's own list when `commitlint.config.*` or `CONTRIBUTING.md` defines
one; this list is not exhaustive and is not spec-defined.

| Type | Use for |
| --- | --- |
| `feat` | A new feature |
| `fix` | A bug fix |
| `docs` | Documentation only |
| `style` | Formatting, whitespace, semicolons — no logic change |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `perf` | Performance improvement |
| `test` | Adding or correcting tests |
| `build` | Build system or external dependencies (npm, uv, docker, …) |
| `ci` | CI configuration and scripts |
| `chore` | Routine tasks, no production code change |
| `revert` | Reverts a previous commit |

## GitHub closing keywords

GitHub honors its closing keywords only as `Closes #412` / `Fixes #412` /
`Resolves #412` — **no colon**. `Fixes: #412` is a valid commit trailer but does
**not** auto-close the issue. Use `Refs #412` when you want to link without
closing.

## Examples

Subject only:

```
feat(lang): add Polish language
docs: update README install steps
style: reformat with prettier
test(api): add coverage for 404 responses
refactor(parser): extract token validation into helper
perf(query): cache repeated DB lookups
build(deps): bump uv to 0.5.2
ci: add release workflow for tagged builds
chore: remove unused imports
```

Body plus multiple footers — one per line, after one blank line:

```
fix(parser): handle multiple spaces in string literals

The lexer collapsed whitespace inside string literals, so values with runs of
spaces were silently truncated.

Refs #412
Acked-by: Dana <dana@example.com>
Co-authored-by: Sam <sam@example.com>
```

Revert — cite the reverted SHA in the body:

```
revert: add dark mode toggle

This reverts commit 1a2b3c4d.
```

A footer that should auto-close the issue on merge uses the no-colon form:
`Closes #412`, never `Closes: #412`.

## Scope tips (convention)

- Keep scopes short and consistent across the repo (`api`, `cli`, `ui`, `db`).
- Omit the scope when the change is repo-wide or a scope adds no information.
- Subject in imperative mood, lowercase first letter, no trailing period, ≤72
  chars (50–72 reads best in `git log --oneline`).
- Body lines wrapped at ~72–100 chars.

## Why it matters

- Automatic semantic versioning: `fix` → PATCH, `feat` → MINOR, breaking → MAJOR.
- Auto-generated changelogs (`semantic-release`, `commitizen`, `git-cliff`).
- A `git log` that is skimmable and searchable by type and scope.

## Troubleshooting

- **Multiple unrelated changes in the diff** → recommend splitting into separate
  commits/PRs; draft for the primary one.
- **No issue number given** → omit the reference. Never invent one.
- **Ambiguous intent** → ask one question: "Is this a feature or a bug fix?"
- **Breaking change unclear** → default to non-breaking and say compatibility was
  assumed.
- **`commit-msg` hook rejects the message** → read the hook's error, fix the
  message, re-run `git commit`. Do not use `--no-verify`.
- **Repo defines its own type list** → use that list, not the table above.
