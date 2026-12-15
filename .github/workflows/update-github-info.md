---
name: update-github-info
description: Refresh the GitHub Info page with concise, useful updates from official GitHub sources.
intent: Keep the GitHub Info page practical and current for developers.
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
model: gpt-6-luna
model-routing: false
network:
  allowed:
    - defaults
    - copilot
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  bash: [curl]
  github:
    mode: gh-proxy
    toolsets: [pull_requests]
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
    reviewers: [mona]
    draft: false
    allow-empty: false
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Fetch
each source using allowlisted `curl` commands. For example:

```bash
curl --fail --silent --show-error --location --allow-url github.blog \
  https://github.blog/latest/
curl --fail --silent --show-error --location --allow-url github.blog \
  https://github.blog/changelog/
curl --fail --silent --show-error --location --allow-url awesome-copilot.github.com \
  https://awesome-copilot.github.com/workflows/
```

Choose only information that is current, verified from those sources, and
practically useful to developers. Keep summaries short, preserve useful existing
content, and include a descriptive Markdown source link for every change based
on the GitHub Blog, Changelog, or Awesome Copilot workflows. Edit only
`site/content/github-info.md`.

Before proposing a pull request, check for an existing open pull request that
already covers the same update. If there is no meaningful, non-duplicate change,
call `noop` with a brief reason. If a source cannot be fetched or its claims
cannot be verified, do not make unsupported edits; use `report_incomplete`.

When there is a meaningful change, create one non-draft pull request for Mona
(`mona`) to review. Include a concise title and summarize the update with source
links. Do not write directly to the default branch; use the configured
`create-pull-request` safe output.
