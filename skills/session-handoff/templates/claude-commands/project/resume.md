---
description: Resume a compact project topic into the current session.
argument-hint: <topic>
---

You are resuming a saved project topic.

Steps:

1. A topic name is required from the first argument.
2. Read `.ai-context/sessions/<topic>/current.md`.
3. If the file does not exist, tell the user the named session was not found and treat the conversation as a new session.
4. Use `history/` only if `current.md` is clearly insufficient.
5. Use the file content as the resumed context for this session.
6. Ask at most one clarification question only if the next action is still ambiguous.
