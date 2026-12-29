---
name: update-github-info
description: Propose practical, source-backed updates to the GitHub Info page for Mona's review.
intent: Keep the GitHub Info page accurate with concise, practical updates backed by official GitHub sources.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    base-branch: main
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md` before editing. Use the web-fetch tool to fetch:

- https://github.blog/latest/
- https://github.blog/changelog/

Identify only recent, reliable items that help developers learn GitHub faster and fit the site's existing themes. Keep updates short and practical. Edit only `site/content/github-info.md`, preserve its existing purpose and structure, and cite the relevant GitHub Blog or Changelog source with a direct link for each sourced update. Do not invent details or add items that are not useful or sufficiently supported.

If neither page provides a worthwhile, sufficiently supported update, leave the file unchanged and call `noop` with a brief reason. Otherwise, use the configured `create-pull-request` safe output to open a non-draft pull request targeting `main`; summarize the update and its sources, and ask Mona to review it. Never write directly to `main`, use another write mechanism, or merge the pull request.
