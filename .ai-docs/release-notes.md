# Release Notes Mechanism

This repository uses a curated release notes process. When a Pull Request (PR) that touches a material path is merged to `main`, the PR body becomes the body of the merge commit. A release job reads that merge commit and produces the GitHub Release body from it.

---

## Who writes the curated body and where

The author of each PR that touches a material path writes the release summary. The PR template contains a **"Release summary"** section. In that section, the author writes 1–3 plain-language lines describing what changes for operators. This content **must** be placed in the PR body (not the PR title, not a comment). The PR body becomes the merge commit body because of the merge-commit settings described below.

---

## Merge setting that must stay

The repository merge-commit settings are:

- `merge_commit_title = PR_TITLE`
- `merge_commit_message = PR_BODY`

These settings **must not be changed**. If they are changed to anything else (e.g., using the commit titles or squashed commit messages), the curated body will not reach the release.

The repository uses **merge commits only**. Squash merges and rebase merges are disabled. Every PR targeting `main` produces a merge commit.

---

## How the body reaches the release

1. A PR targeting `main` is merged with a merge commit. The merge commit body equals the PR title, a blank line, then the PR body.
2. If the merge touches a material path, the publish job in `.github/workflows/build.yml` runs.
3. The "Create GitHub release" step in that workflow:
   - Builds the release body: first an image/digest line and download block, then a `---` rule, then `## 📝 Release Notes` followed by the merge commit message.
   - Writes that body to a file `release-notes.md`.
   - Runs: `gh release create "$VTAG" <assets> --title "$VTAG" --notes-file release-notes.md`
4. Merges that touch no material path (documentation-only changes) do not trigger a release.

Version bumps are chosen by `#major` or `#minor` appearing anywhere in the merge commit message, which includes the PR title and body.

The commit message extracted is `git log -1 --pretty=format:%B` of the pushed merge commit.

---

## Checklist for the PR author

Before merging a PR that will produce a release:

- [ ] **Write the release summary** in the PR body under the "Release summary" section (1–3 plain-language lines).
- [ ] **Do not put the summary in the PR title or comments** — it must be in the PR body.
- [ ] **Leave the merge dialog title and body unedited** — do not modify them at merge time.
- [ ] **Include `#major` or `#minor` anywhere in the merge commit message** if the version should bump.
- [ ] **Confirm the merge touches a material path** — docs-only merges will not create a release.
