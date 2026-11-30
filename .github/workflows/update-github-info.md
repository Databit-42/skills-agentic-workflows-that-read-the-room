---
name: update-github-info
description: Propose practical GitHub Info updates from the latest official GitHub Blog and Changelog stories.
intent: Keep the GitHub Info page current with concise, useful updates backed by official GitHub sources for Mona to review.
strict: true
on:
  schedule: daily
  workflow_dispatch:
  skip-if-match: 'is:pr is:open in:title "[update-github-info] "'
permissions:
  contents: read
checkout:
  fetch-depth: 1
network:
  allowed:
    - github.blog
    - github.com
engine:
  id: copilot
  copilot-sdk: true
tools:
  edit: true
  web-fetch: {}
safe-outputs:
  create-pull-request:
    title-prefix: "[update-github-info] "
    base-branch: main
    draft: false
    reviewers:
      - monalisa
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md`. Use `web-fetch` to
read both `https://github.blog/latest/` and `https://github.blog/changelog/`,
then fetch the original pages for any stories you may use.

Select up to three recent, non-duplicative updates that provide practical
guidance for developers and fit Mona's editorial angle. Use only facts verified
in the official sources. Update the existing page in its current style, keep
summaries short and practical, and link each update to its GitHub Blog or
Changelog source. Do not copy lengthy source text or edit any other file.

If either required page cannot be fetched, do not edit or propose changes; use
`report_incomplete` with the unavailable source. If no qualifying update adds
useful information beyond the current page, use `noop` with a brief reason.
Otherwise, use the configured `create-pull-request` safe output to open one
pull request against `main` for Mona to review. Include a concise summary and
the source links in the pull request description. Never write directly to
`main` or use another mechanism to publish changes.
