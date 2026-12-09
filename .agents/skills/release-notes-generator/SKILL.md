---
name: release-notes-generator
description: Generates release notes for the current version by comparing the changes since the previous released version (git tag). Use when the user says "release notes", "generate release notes", "notas de release", or asks what changed since the last version/release.
license: MIT
metadata:
  author: rainingdaemons/agents
  version: "1.0"
---

# Release Notes Generator

Writes `.agents/notes/release-notes-x.y.z.md` (`x.y.z` = current version) describing what changed since the previous released version.

## How releases work here (from `.gitlab-ci.yml`)

- The version lives in `tauri/src-tauri/Cargo.toml` (`version = "1.2.0+dev"`). The release version **drops the build metadata**: `1.2.0+dev` → `1.2.0`.
- A release is cut only when a `release/*` branch is merged into `main`. The `release:create` job then creates the tag `v<version>` (lightweight tag) and a GitLab release. If the tag already exists the merge is not a new release.
- Therefore release tags are `v*` (e.g. `v1.1.0`, `v1.2.0`), and the **previous version** is the latest `v*` tag by semver that is reachable from the target commit.

## Step 1: Resolve versions and range

Run from the repo root (`audioland/desktop`):

```bash
VERSION=$(grep -m1 '^version' tauri/src-tauri/Cargo.toml | sed -E 's/version = "([^"+]*).*/\1/')
git status --porcelain
git tag -l 'v*' --sort=-v:refname
git log -1 --format='%h %s'
```

Decide the range:

| Situation | Previous version | Range |
|---|---|---|
| Tag `v$VERSION` **exists** (release already cut) | Highest `v*` tag below `v$VERSION` | `<prev>..v$VERSION` |
| Tag `v$VERSION` **does not exist**, working tree clean | Highest `v*` tag reachable from HEAD | `<prev>..HEAD` |
| Tag `v$VERSION` does not exist, working tree **dirty** (uncommitted changes) | Highest `v*` tag reachable from HEAD | `<prev>..HEAD` **plus** the uncommitted diff |

Use `git describe --tags --abbrev=0 --match 'v*' HEAD` to verify the previous tag is an ancestor of HEAD. Never invent versions: if `Cargo.toml` can't be parsed or no `v*` tag exists, say so and ask.

## Step 2: Confirm with the user when unsure

**Ask for confirmation (use AskUserQuestion) when any of these is true:**

- The working tree has uncommitted changes (the "last commit" does not include everything).
- You can't tell which commit is the last one of the release (e.g. no tag for the current version and HEAD is not clearly the release tip, or the branch is not `develop`/`release/*`/`main`).
- The previous tag is ambiguous (several candidates, or the tag is not an ancestor of HEAD).

The question must state exactly what you are going to compare, for example:

> I'll generate the notes for **1.2.0** comparing from **v1.1.0** to the current state (HEAD `c4029ed` + uncommitted changes in 3 files). Continue?

Offer options such as: proceed as described / commit first / use a different base version or commit. If none of the conditions apply, still print the range in one line (`Comparing v1.1.0 → HEAD (1.2.0)`) and continue.

## Step 3: Gather the changes

```bash
git log --no-merges --format='%h%x09%s' <range>
git diff --stat <prev>..<end>          # add the working tree when dirty: git diff --stat <prev>
git diff --name-status --diff-filter=A <range> -- .agents/changes/
```

- Commits follow `feat|fix|hotfix|refactor|chore|docs|test|ci(scope): description`; group by type.
- Read the changelog/specification files **added** in the range (`.agents/changes/YYYY-MM-DD-cN-changelog.md`); they hold the intent behind the commits and are the best source for user-facing wording.
- Look at the diff only where commits/changelogs are unclear. Ignore generated paths (`gen/schemas`, lockfiles) except to note dependency bumps.
- Detect breaking changes: config format (`config.example.toml`), API client contract, removed features, license/version bumps.

## Step 4: Write the notes

Create `.agents/notes/release-notes-<VERSION>.md` (create the folder if missing). If the file already exists, ask before overwriting. Write for **users**, not developers: describe behaviour, not files.

```markdown
# Audioland Desktop <VERSION>

Released: <date of tag, or "unreleased">  ·  Previous version: <prev without v>  ·  Range: `<prev>..<end>`

## Highlights
2–4 bullets with the most important changes.

## New features
- ...

## Improvements
- ...

## Bug fixes
- ...

## Breaking changes / upgrade notes
- ... (omit the section if none)

## Internal
- Dependencies, CI, docs, tests, refactors (short, grouped).
```

Rules:
- Omit empty sections. Merge duplicate commits into one bullet (e.g. a fix and its follow-up).
- One line per change, present tense, no commit hashes in the body (optional short hashes only in the Internal section).
- Don't claim anything you didn't verify in commits, changelogs or the diff.
- Write in English, matching `.agents/changes/`, unless the user asks for another language.
- Do not commit, tag or push; this skill only writes the notes file.

## Step 5: Report

Tell the user the file path, the version range used (`vPREV → VERSION`), and anything you could not determine or that needs their review.
