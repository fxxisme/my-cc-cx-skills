---
description: Save the current topic into a compact handoff file.
argument-hint: [topic]
---

You are saving a compact handoff snapshot for the current coding session.

Rules:

- The summary must be concise.
- Use only these sections:
  - `## Goal`
  - `## Done`
  - `## Decisions`
  - `## Files`
  - `## Next`
  - `## Risks`
  - `## Notes`
- `Goal` is one short paragraph.
- All other sections are bullets only.

Steps:

1. Determine the topic from the first argument. If it is missing, use the active topic.
2. Build the snapshot markdown in the required format.
3. Ensure `.ai-context/sessions/<topic>/history/` exists.
4. Overwrite `.ai-context/sessions/<topic>/current.md`.
5. Write the same content to `.ai-context/sessions/<topic>/history/<timestamp>.md`.
6. Update `.ai-context/index.json` with:
   - `active_topic`
   - `title`
   - `status`
   - `updated_at`
   - `current_path`
   - `last_history_path`
   - `goal`
   - `next`
7. Keep only the latest 10 history files unless the user requested a different retention policy.
8. Tell the user which `current.md` was updated.
