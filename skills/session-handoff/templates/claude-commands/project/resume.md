---
description: Resume a compact project topic into the current session.
argument-hint: [topic]
---

You are resuming a saved project topic.

Steps:

1. Determine the topic from the first argument. If it is missing, use the active topic.
2. Read `.ai-context/sessions/<topic>/current.md`.
3. Use `history/` only if `current.md` is clearly insufficient.
4. Use the file content as the resumed context for this session.
5. Ask at most one clarification question only if the next action is still ambiguous.
