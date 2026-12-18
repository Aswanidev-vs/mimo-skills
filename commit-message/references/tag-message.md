# Tag Message Reference

The tag artifact is one file, `tagmsg.txt`, at the repository root: the plain-text
message for an annotated tag, which the user applies with
`git tag -a vX.Y.Z -F tagmsg.txt`. Never run `git tag` or `git push` yourself.

Plain text only — **no Markdown, no backticks, no emoji, ASCII hyphens only**
(write `?` or the word out instead of a symbol). UTF-8, LF, exactly one trailing
newline.

---

## Step 1: Find the previous tag and read its body

```sh
git for-each-ref refs/tags --sort=-creatordate --format='%(refname:short) %(objecttype)'
git describe --tags --abbrev=0
git for-each-ref refs/tags/<prev> --format='%(contents)'
```

- Use the nearest reachable **annotated** tag (`objecttype` = `tag`) as the model.
  A lightweight tag (`objecttype` = `commit`) carries no message of its own, so
  `%(contents)` would just return the commit message — skip it and look further
  back, or fall back to the generic template below.
- The previous tag for the compare link is the closest tag of either kind
  (`git describe --tags --abbrev=0`).

## Step 2: Determine the new version

From the user's request when they name it ("tag message for v0.6.2"). Otherwise
read the repo's manifest at HEAD — `package.json`, `pyproject.toml`,
`Cargo.toml`, `manifest.json` — and confirm the bump actually happened with
`git diff <prev>..HEAD -- <manifest>`. Never invent a version number, and never
write a tag message for a version the tree does not contain: say so and stop.

## Step 3: Mirror the previous tag's structure

Reproduce the shape of the previous tag's body exactly, substituting the new
version and the new changes:

- the **title line** it uses (`<name> vX.Y.Z`, or just `vX.Y.Z`);
- the **one-line summary** under it;
- its **section headings** and their underline style (e.g. `Fixes` underlined with
  `-----`), keeping the headings that still apply and adding only ones the new
  changes justify;
- its **bullet marker** (`- `), wrapping and indentation;
- any **indented block** it carries (for example an `Upgrade with:` line with an
  install command) — reproduce it verbatim with the new version substituted;
- its **closing line**, usually a `Full changelog:` compare URL.

The change content comes from `git log <prev>..HEAD --oneline` plus the diff:
group the commits under the section headings, one bullet per user-visible change,
area-prefixed (`updater: retry downloads after a dropped connection`) where the
previous tag does that. Reference pull requests or issues only when the repo's
previous tag references them and the numbers are real.

## Step 4: Fallback template (no annotated previous tag)

```text
vX.Y.Z

<one-line summary of the release>

Changes
-------
- <area>: <what changed and why>
- <area>: <what changed and why>

Full changelog: https://github.com/<owner>/<repo>/compare/<prev>...<new>
```

## Compare link

Build it from the real remote, never from a guessed slug:

```sh
gh repo view --json nameWithOwner -q .nameWithOwner
git remote get-url origin
```

`https://github.com/<owner>/<repo>/compare/<prev>...<new>` where `<new>` is the new
tag. Omit the closing line entirely when the remote is not GitHub or when there is
no previous tag to compare against.

---

## Worked example A — mirrored structure

Previous tag body (`git for-each-ref refs/tags/v0.6.0 --format='%(contents)'`):

```text
tool v0.6.0

First stable release

Fixes
-----
- updater: create the config directory before writing
- window: keep the layout when the sidebar is collapsed

Build
-----
- release: publish the wheel for all platforms

Upgrade with:
    uv tool install --force git+https://github.com/owner/tool.git@v0.6.0

Full changelog: https://github.com/owner/tool/compare/v0.5.0...v0.6.0
```

Drafted `tagmsg.txt` for the next tag:

```text
tool v0.6.1

Fix the updater retry path and cut a smaller build

Fixes
-----
- updater: retry the download after a dropped connection
- window: restore the sidebar width when the window is resized

Build
-----
- release: drop the unused debugging symbols from the archive

Upgrade with:
    uv tool install --force git+https://github.com/owner/tool.git@v0.6.1

Full changelog: https://github.com/owner/tool/compare/v0.6.0...v0.6.1
```

## Worked example B — fallback template

```text
v1.2.0

Add CSV export and fix the pagination off-by-one

Changes
-------
- export: add a CSV download for the filtered result set
- api: fix pagination returning one duplicate row per page boundary
- docs: document the export endpoint in the README

Full changelog: https://github.com/owner/project/compare/v1.1.0...v1.2.0
```

---

## Output rules

- Write to `tagmsg.txt` at the repository root; plain text, UTF-8, LF, one
  trailing newline. No fence, no preamble, no command.
- Overwrite an untracked `tagmsg.txt`; stop and warn if `git ls-files tagmsg.txt`
  shows it is tracked.
- Read the file back to verify before reporting; then report the path and the
  version it names — never paste the message into chat.
- Do not run `git tag`, `git push`, or anything that publishes the tag.
