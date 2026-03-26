---
name: session-handoff
description: Use this skill when the user wants to save a coding session into a compact handoff file and resume it later without carrying the full old context. It is for project-scoped, topic-scoped session summaries, resume prompts, and keeping current context files small.
---

# Session Handoff

This skill manages project-local handoff files under `.ai-context/` so a future session can resume work without loading the whole prior conversation.
The agent should create and update these files directly. Do not require a separate helper CLI.

## When To Use

Use this skill when the user asks to:

- save the current session
- resume a prior topic
- compact project context
- keep multiple topics separate inside one repository

## Storage Model

For each project:

```text
.ai-context/
  index.json
  sessions/
    <topic>/
      current.md
      history/
```

Rules:

- One project has many topics.
- One topic has one `current.md`.
- `current.md` is the only resume source.
- `history/` is for audit and fallback, not default loading.
- `active_topic` may record the most recently saved topic, but it must not be used as implicit resume target.

`index.json` shape:

```json
{
  "version": 1,
  "active_topic": "auth-refactor",
  "topics": {
    "auth-refactor": {
      "title": "Auth Refactor",
      "status": "active",
      "updated_at": "2026-03-26T00:00:00Z",
      "current_path": ".ai-context/sessions/auth-refactor/current.md",
      "last_history_path": ".ai-context/sessions/auth-refactor/history/2026-03-26T00-00-00Z.md",
      "goal": "short goal",
      "next": ["next smallest action"]
    }
  }
}
```

## Required Summary Shape

Every handoff must stay concise and only include these sections:

```md
## Goal
## Done
## Decisions
## Files
## Next
## Risks
## Notes
```

Constraints:

- `Goal` is 1 short paragraph.
- Every other section is bullets only.
- Avoid long prose, stack traces, and large code blocks.
- Mention only files that matter to the next session.
- `Next` must describe the next smallest useful action.

## Write Workflow

When the user asks to save or hand off a session:

1. Determine the topic.
2. If the user specified a topic name, use it.
3. If the user did not specify a topic, infer a concise topic slug from the user's current task description.
4. The inferred name should be short, stable, and human-recognizable.
5. Ensure these paths exist:

```text
.ai-context/
.ai-context/index.json
.ai-context/sessions/<topic>/
.ai-context/sessions/<topic>/history/
```

6. Produce a compact summary with the required sections.
7. Overwrite:

```text
.ai-context/sessions/<topic>/current.md
```

8. Write the same summary to:

```text
.ai-context/sessions/<topic>/history/<timestamp>.md
```

Timestamp format:

```text
YYYY-MM-DDTHH-mm-ssZ
```

9. Update `.ai-context/index.json`:

- set `active_topic`
- upsert `topics[topic]`
- store `title`, `status`, `updated_at`, `current_path`, `last_history_path`, `goal`, `next`

10. Keep only the latest 10 history files for that topic unless the user asks otherwise.
11. If `.gitignore` exists and does not already contain `.ai-context/`, append it unless the user explicitly wants these files committed.

For first-time setup:

- if `.ai-context/index.json` does not exist, create it
- do not require an explicit "start" step before saving

## Resume Workflow

When the user asks to continue a topic:

1. A topic name is required.
2. Do not implicitly resume from `active_topic`.
3. Read only `.ai-context/sessions/<topic>/current.md`.
4. If that topic does not exist, tell the user it was not found and treat the conversation as a new session unless the user chooses another name.
5. Use `history/` only if current information is clearly insufficient.
6. Present the resumed context in a compact form.
7. Ask at most one clarification question if the next action is still ambiguous.

## Topic Discipline

- Use one topic per coherent task, bug, or feature.
- Do not mix unrelated tasks into one topic.
- Prefer stable slugs such as `auth-refactor`, `payment-bugfix`, `release-v1-4`.

## Compression Policy

- Overwrite `current.md` on every handoff.
- Keep only a small rolling history.
- Do not append entire conversations into `.ai-context/`.
- Do not store long logs, stack traces, or pasted source files in summaries.
- `Next` must stay action-oriented so the next session can start immediately.

## Example Prompting

Natural save:

```text
保存当前会话。
```

Save with explicit name:

```text
保存当前会话，名称：homepage-bugfix
```

Natural resume with explicit name:

```text
恢复会话：homepage-bugfix
```
