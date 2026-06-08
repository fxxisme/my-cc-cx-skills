---
name: ui-concept-designer
description: Create polished, previewable, lightly interactive UI concept prototypes from product, business, or feature requirements without binding the result to a production tech stack. Use when the user wants attractive UI directions, clickable demos, simple interaction showcases, static HTML previews with JavaScript, disposable React/Vue prototypes, or a pure UI page demo without design rationale, style explanation, recommendation text, or side annotations.
---

# UI Concept Designer

## Overview

Produce a high-quality interactive UI concept, not production application code. Treat implementation technology as a disposable rendering medium and preserve the design intent so a later implementation can be rebuilt with the target project's existing style, components, and architecture.

## Core Contract

- Do not assume or require a specific stack, CSS framework, component library, or design system.
- Prefer the simplest previewable artifact that can express the idea well. Default to `index.html` with embedded CSS and JavaScript that can be opened directly.
- Default to a clickable demo, not a static mockup. Include lightweight interactions that demonstrate the intended workflow.
- Use React, Vue, Vite, Next, Nuxt, Tailwind, component libraries, canvas, or SVG only when they help express the concept faster or more accurately.
- Do not present prototype code as production-ready code unless the user explicitly asks for production implementation.
- Keep production migration separate: the prototype communicates visual direction; the target project decides final components, styling primitives, state management, routing, and data flow.
- Avoid changing an existing app unless the user explicitly asks to implement the concept there.
- Keep the generated page pure: it should look like the actual product UI, not a design review document.
- Do not add visible design notes, rationale panels, recommendation sections, style descriptions, implementation guidance, or "how to use this prototype" text inside the page.

## Workflow

1. Extract the product goal, primary users, domain, main workflow, required content, and any constraints from the user's request.
2. If key information is missing, make conservative assumptions and state them briefly. Ask a question only when the visual direction would be risky or impossible without it.
3. Internally compare 2-3 visual directions when the user has not already chosen a style, then implement the strongest one directly. Do not output the alternatives or explain the recommendation unless the user explicitly asks.
4. Create a preview artifact for the chosen direction with simple, business-relevant interactions.
5. Self-check the artifact by reading the interaction code and, when feasible, opening/running it manually. Browser screenshots are optional, not required.
6. Iterate once on obvious functional or layout issues before handing off.
7. Deliver only the preview path or URL and any essential open/run instruction. Do not include design rationale, UI style explanation, or migration suggestions unless the user explicitly asks.

## Artifact Selection

Choose the least restrictive artifact that satisfies preview quality:

- Standalone HTML: default for fast interactive concepts, dashboards, landing sections, forms, modals, mobile screens, and business workflows. Create `index.html` with embedded CSS and JavaScript for the demo interactions.
- Small React/Vue project: use when component state, repeated complex views, or realistic interaction improves the concept more than plain HTML.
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
- Put only product-facing text in the UI. Remove meta copy such as "design direction", "visual intent", "migration notes", "style guide", "recommendation", "prototype notes", or similar explanatory labels.

## Interaction Quality Bar

Include enough interaction for the user to understand how the UI behaves:

- Provide clickable primary flows such as tab switching, filters, search, row selection, detail panels, drawers, modals, steppers, accordions, inline editing, toggles, or status transitions.
- Treat primary controls as real demo controls, not decoration. Main buttons, filters, tabs, list rows, modal/drawer triggers, and form actions should be clickable and visibly update the UI. Hide or disable controls that cannot be meaningfully demonstrated.
- Use small in-memory mock data where needed. Do not wire real APIs unless the user explicitly asks.
- Make controls visibly respond to user actions: selected states, changed counts, filtered lists, active steps, submitted form feedback, or detail content updates.
- Keep interactions deterministic and local to the prototype. Avoid complex app architecture, routing, persistence, authentication, or backend simulation unless needed to explain the concept.
- Prefer realistic microcopy and sample data so the demo feels like the target business workflow rather than a generic design exercise.
- If the user provides existing module code, base the interactions on the module's real states, actions, and transitions.

## Preview And Validation

If a static HTML file works by opening it directly, do not start a dev server. Provide the file path.

If a framework project or local server is needed:

1. Start the dev server when feasible.
2. Provide the local URL.
3. Keep the server session alive only if needed for the user to inspect it.

Before final delivery, do a lightweight self-check of the main interaction path. Do not require screenshots. If the prototype cannot be run or opened in the current environment, state that clearly and mention the residual risk.

## Handoff Shape

Keep the final response minimal:

```md
## Preview
- Path or URL:
```

Mention validation only when something important could not be checked. Do not provide design advice, style descriptions, or migration notes unless requested.
