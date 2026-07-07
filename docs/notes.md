---
type: Notes
title: Notes
description: Gotchas and working notes for Memories.
tags: [notes, security]
timestamp: 2026-07-06T00:00:00Z
---

# Notes

- Do not copy credentials, auth tokens, or endpoint secrets from existing notes into documentation.
- Consider rotating any token-like values currently stored in repository history before publishing.
- Prefer secret-audit commands that report file names only; avoid commands that echo suspected secret values into terminal logs.
