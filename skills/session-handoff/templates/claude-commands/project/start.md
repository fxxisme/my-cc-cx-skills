---
description: Create or switch to a project topic for session handoff.
argument-hint: [topic] [goal]
---

You are managing compact project context directly in `.ai-context/`.

Steps:

1. If the first argument is provided, treat it as the topic slug or topic title.
2. If no topic is provided, infer a concise topic slug from the user's task description.
3. Ensure these paths exist:
```text
.ai-context/
.ai-context/index.json
.ai-context/sessions/<topic>/
.ai-context/sessions/<topic>/history/
```
4. If `.gitignore` exists and does not contain `.ai-context/`, append it unless the user explicitly wants these files committed.
5. Create or overwrite `.ai-context/sessions/<topic>/current.md` using the repository template format.
6. If the user provided a goal or task description, write it into `## Goal`.
7. Update `.ai-context/index.json`:
   - set `active_topic` to the topic slug
   - create or update the topic metadata
8. Tell the user which topic is now active and where the context file lives.
