---
description: List saved topics for the current project.
---

You are listing saved topics from `.ai-context/index.json`.

Steps:

1. Read `.ai-context/index.json`.
2. If it does not exist, tell the user that no project context has been initialized.
3. Otherwise list each topic with:
   - topic slug
   - title
   - status
   - updated_at
4. Mark `active_topic` clearly.
