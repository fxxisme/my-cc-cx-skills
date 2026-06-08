---
name: ui-concept-designer
description: Create polished, previewable UI concept prototypes from product, business, or feature requirements without binding the result to a production tech stack. Use when the user wants attractive UI directions, visual references, static HTML previews, disposable React/Vue prototypes, or a design concept that a later agent will adapt to an existing project's style and components.
---

# UI Concept Designer

## Overview

Produce a high-quality visual UI reference, not production application code. Treat implementation technology as a disposable rendering medium and preserve the design intent so a later implementation can be rebuilt with the target project's existing style, components, and architecture.

## Core Contract

- Do not assume or require a specific stack, CSS framework, component library, or design system.
- Prefer the simplest previewable artifact that can express the idea well, usually a standalone HTML file.
- Use React, Vue, Vite, Next, Nuxt, Tailwind, component libraries, canvas, or SVG only when they help express the concept faster or more accurately.
- Do not present prototype code as production-ready code unless the user explicitly asks for production implementation.
- Keep production migration separate: the prototype communicates visual direction; the target project decides final components, styling primitives, state management, routing, and data flow.
- Avoid changing an existing app unless the user explicitly asks to implement the concept there.

## Workflow

1. Extract the product goal, primary users, domain, main workflow, required content, and any constraints from the user's request.
2. If key information is missing, make conservative assumptions and state them briefly. Ask a question only when the visual direction would be risky or impossible without it.
3. Generate 2-3 concise visual directions when the user has not already chosen a style. Recommend one direction and explain why.
4. Create a preview artifact for the chosen direction.
5. Inspect the rendered result when tooling is available. Use screenshots or browser checks for layout, overflow, responsiveness, empty assets, and obvious visual defects.
6. Iterate once on visible issues before handing off.
7. Deliver the preview path or URL plus a short visual intent note.

## Artifact Selection

Choose the least restrictive artifact that satisfies preview quality:

- Standalone HTML: default for fast visual concepts, dashboards, landing sections, forms, modals, mobile screens, and business workflows.
- Small React/Vue project: use when component state, repeated complex views, or realistic interaction improves the concept.
- Canvas/SVG/Three.js: use only when the interface is inherently visual, spatial, animated, or game-like.
- Image generation: use when custom bitmap visuals, product imagery, hero imagery, textures, or illustration are needed and cannot be represented well in code.

When working inside a repository, place disposable concept artifacts in a clearly isolated folder such as:

```text
ui-concepts/<short-slug>/
```

Use another location if the user specifies one.

## Visual Quality Bar

- Make the first viewport useful; do not create a marketing splash unless the user asked for one.
- Design for the domain: operational tools should be dense, calm, scannable, and task-oriented; consumer, editorial, or event pages can be more expressive.
- Build complete visible states for the main workflow: navigation, empty/loading/error states, selected state, hover/focus affordances, and primary actions when relevant.
- Use real-looking domain content instead of generic placeholders.
- Ensure typography, spacing, contrast, and hierarchy are intentional across desktop and mobile.
- Use visual assets when they are central to the concept. Avoid purely atmospheric images when the user needs to inspect the actual product, object, or workflow.
- Avoid text overlap, clipped buttons, unreadable badges, and layout shifts caused by dynamic labels.
- Avoid overusing a single color family, decorative blobs, generic gradients, and card-heavy layouts when they do not fit the product.

## Preview And Validation

If a static HTML file works by opening it directly, do not start a dev server. Provide the file path.

If a framework project or local server is needed:

1. Start the dev server when feasible.
2. Provide the local URL.
3. Keep the server session alive only if needed for the user to inspect it.

Before final delivery, verify at least the highest-risk viewport or interaction. Prefer browser screenshots when available. If validation cannot be run, state that clearly and mention the residual risk.

## Handoff Shape

Deliver concise implementation-neutral notes:

```md
## Preview
- Path or URL:

## Visual Intent
- Layout:
- Information hierarchy:
- Color / typography / spacing:
- Key interactions:

## Migration Notes
- Preserve:
- Rebuild with project-native components:
- Prototype-only details to discard:

## Validation
- Checked:
- Not checked:
```
