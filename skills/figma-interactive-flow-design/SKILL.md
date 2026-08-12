---
name: figma-interactive-flow-design
description: "Audit, plan, extend, build, and validate usable product interaction flows in Figma. Use when Codex must inspect an existing Figma prototype, preserve its visual language, complete missing pages or states, connect controls to meaningful outcomes, organize reusable components and overlays, design end-to-end user flows, or verify that a Figma flow is visually coherent and behaviorally complete across desktop, mobile, SaaS, admin, approval, commerce, operations, or other product domains."
---

# Figma Interactive Flow Design

## Purpose

Turn product requirements and existing Figma evidence into understandable, usable, reusable, and verifiable interaction flows. Keep business rules project-specific; enforce the same design discipline across domains.

## Select the operating mode

Classify the request before acting:

- **Plan**: inspect and return a page, flow, component, and interaction plan without editing Figma.
- **Audit**: inspect and report issues without editing Figma.
- **Build**: create or modify the approved scope, then verify it.
- **Repair**: correct identified design or prototype problems, then verify affected flows.
- **Validate**: inspect visual and structural results without expanding scope.
- **Full workflow**: audit, plan, build, and validate when the user explicitly requests implementation.

Do not write to Figma in Plan, Audit, or Validate mode. Treat requests such as "先看", "先给方案", "检查", or "总结问题" as read-only unless the user separately authorizes edits.

## Prepare Figma tools

Load the required foundational Figma skills before calling their tools:

1. Load `figma:figma-use` before every `use_figma` call.
2. Also load `figma:figma-generate-design` when translating requirements or screens into Figma layouts.
3. Also load `figma:figma-generate-library` when creating or changing tokens, components, variants, or a design system.
4. Load `figma:figma-use-figjam` for FigJam-specific work.
5. Load `figma:figma-generate-diagram` before every diagram-generation call.
6. Load `figma:figma-create-new-file` before every new-file call.

Read [tool-workflow.md](references/tool-workflow.md) before any Figma inspection or mutation. Follow the narrowest tool path that satisfies the request.

## Execute the workflow

### 1. Establish context

Identify the target file, page, selection, platform, requested scope, and whether existing design must be preserved. Discover these from available context and Figma before asking the user.

Do not assume a blank canvas. Do not replace, delete, or reorganize user-owned work outside the approved scope.

### 2. Audit before designing

Inspect representative screens, navigation, page hierarchy, components, variables, styles, overlays, prototype reactions, and screenshots. Read [design-audit.md](references/design-audit.md) and produce an evidence-backed inventory.

Identify:

- existing and missing screens;
- incomplete, incorrect, or intentionally inactive controls;
- reusable components and overlays;
- visual patterns worth extending;
- broken, ambiguous, duplicate, or dead-end flows.

### 3. Define the project interaction contract

Separate universal rules from project policy. Read [interaction-semantics.md](references/interaction-semantics.md) and fill the relevant parts of [project-profile-template.md](references/project-profile-template.md).

Do not encode one project's navigation rule as a universal rule. Determine whether each control represents global navigation, local context switching, data manipulation, an overlay task, a workflow transition, or a child task.

### 4. Build the coverage model

Read [flow-coverage.md](references/flow-coverage.md). Map each user goal from entry to observable outcome, including normal, alternate, validation, cancellation, failure, permission, empty, and terminal states where applicable.

Require every meaningful action to have one of these documented outcomes:

- navigate to a defined destination;
- switch a local state or component variant;
- open a specific reusable overlay or subflow;
- submit data and show a real resulting state;
- intentionally do nothing because the control is active, disabled, unavailable, or decorative.

Never use generic placeholder feedback such as "operation completed" as a substitute for the actual result.

### 5. Reuse before creating

Read [reuse-strategy.md](references/reuse-strategy.md). Reuse existing shells, layouts, components, variants, styles, and overlays before creating new ones.

Create one canonical reusable component for repeated behavior. Represent state differences with variants and content differences with instances or properties. Keep local content switches within the same page context instead of duplicating unrelated full pages.

### 6. Implement in small verified batches

Build in this order unless project evidence requires otherwise:

1. navigation and page shell;
2. list, search, filter, and entry states;
3. detail and local content states;
4. forms and selectors;
5. shared overlays and confirmations;
6. success, failure, empty, disabled, and permission states;
7. prototype reactions and flow starting points.

After each coherent batch, inspect node structure and render a screenshot. Correct structural or visual defects before expanding the next batch.

### 7. Validate twice

Run both validation passes:

- **Structural validation**: verify destinations, reactions, component reuse, local-state behavior, closing paths, pagination, intentional no-action controls, and complete flow exits.
- **Visual validation**: verify hierarchy, layout, density, text, realistic data, states, alignment, overflow, accessibility basics, and consistency with the strongest existing screens.

Read [visual-quality.md](references/visual-quality.md) during visual review and [acceptance-checklist.md](references/acceptance-checklist.md) before declaring completion.

Do not declare completion from successful tool execution alone. Require visual and structural evidence.

## Report the result

Lead with the outcome. Include:

- scope completed or audited;
- important interaction policy applied;
- reusable assets created or reused;
- flows and states covered;
- validation evidence and remaining risks;
- direct Figma links or node identifiers when available.

If blocked, state the exact missing input, failed tool capability, or unresolved project policy. Do not conceal partial coverage.

## Reference routing

- Read [tool-workflow.md](references/tool-workflow.md) for every Figma task.
- Read [design-audit.md](references/design-audit.md) when inspecting or extending existing work.
- Read [interaction-semantics.md](references/interaction-semantics.md) when controls, navigation, tabs, overlays, or transitions are involved.
- Read [flow-coverage.md](references/flow-coverage.md) when designing or validating end-to-end tasks.
- Read [reuse-strategy.md](references/reuse-strategy.md) when creating pages, overlays, components, or variants.
- Read [visual-quality.md](references/visual-quality.md) when creating or reviewing visible UI.
- Read [acceptance-checklist.md](references/acceptance-checklist.md) before completion.
- Read [project-profile-template.md](references/project-profile-template.md) when project-specific interaction policies are missing or need recording.
