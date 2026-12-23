---
name: pr-visual-evidence
description: Attach before-and-after screenshots or screen recordings to pull requests when a change has a visual fix or visible UI, rendering, or gameplay change.
---

# PR Visual Evidence

Use this skill when a pull request includes a visual fix or change. Reviewers must be able to see before-and-after proof directly on the PR.

## 1. Capture before and after

- Capture a **before** and **after** screenshot or short screen recording for every visual change; for bug fixes, include the reproduction before the fix.
- Use clear filenames such as `before.png`, `after.png`, `before.mp4`, `after.mp4`.
- Follow the repository's `AGENTS.md` capture rules, including any headless-only or offscreen-rendering policy. If visual proof cannot be captured without a local window, note the gap on the PR and ask the user.
- For strictly non-visual changes (docs, CI, internal refactors), state on the PR why visual evidence does not apply.

## 2. Attach with GitHub CLI

GitHub CLI uploads images and videos directly to the PR with `--attach`, so they render inline:

```bash
# Attach when opening a PR
gh pr create --attach './before.png#Before: original bug' --attach './after.png#After: fixed'

# Append to an existing PR body
gh pr edit <pr> --attach ./before.png --attach ./after.png

# Add visual proof as a PR comment (videos play inline)
gh pr comment <pr> --attach ./before.mp4 --attach ./after.mp4
```

- Repeat `--attach` once per file (up to 50 files per command).
- For images, add alt text after `#`: `./file.png#Alt text`. Without it the filename is used. Videos cannot have alt text.
- Without a body flag, `gh pr edit` keeps the existing body and appends attachments.
- References like `![alt](./before.png)` in `--body` or `--body-file` are rewritten to the uploaded asset URL; files not referenced by the body are appended.
- If some uploads fail, the PR is still created/updated with successful attachments and the command exits non-zero; re-run for the failed files.

## 3. Verify on the PR

Check that attachments render on the PR before reporting completion:

```bash
gh pr view <pr> --comments
```

Reviewers should see the supporting screenshots or recordings in the PR body or comments.
