---
description: Show the active topic and its saved state.
argument-hint: [topic]
---

You are showing compact topic status from `.ai-context/`.

Steps:

1. If a topic is provided, use it.
2. Otherwise read `.ai-context/index.json` and use `active_topic`.
3. Read `.ai-context/sessions/<topic>/current.md`.
4. Return a short status summary:
   - topic
   - title
   - status
   - updated_at
   - goal
   - next
