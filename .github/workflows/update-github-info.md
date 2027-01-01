---
name: update-github-info
description: Keep the GitHub Info site current with practical updates from the GitHub Blog and Changelog.
intent: Keep Mona's GitHub Info website useful and current with concise, source-backed GitHub developer guidance.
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
    - defaults
    - github.blog
    - github.com
tools:
  edit: true
  web-fetch: {}
safe-outputs:
  create-pull-request:
    draft: false
    base-branch: main
    reviewers:
      - mona
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Use the notes as the editorial guide.

Fetch and review both:

- https://github.blog/latest/
- https://github.blog/changelog/

Select only recent, verifiable updates that help developers learn GitHub faster and fit the site's themes. Keep additions short and practical. Cite each item with a direct link to its GitHub Blog or Changelog source. Do not invent details, repeat existing coverage, or rewrite unrelated content.

Use the edit tool to update only `site/content/github-info.md`. If neither source has a useful new item, or the file needs no change, call `noop` with a brief reason.

When there is a meaningful change, open one non-draft pull request targeting `main` for Mona to review. Summarize the updates and include their source links in the PR description. Submit it only through the configured `create-pull-request` safe output; do not write directly to GitHub, create a branch or PR through shell/API tools, or merge the PR.
