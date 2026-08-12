---
name: frontend-design
description: "Design or redesign distinctive, production-ready web interfaces with intentional visual direction, typography, layout, color, imagery, motion, responsive behavior, UI states, and copy. Use when building or reshaping landing pages, marketing sites, portfolios, product surfaces, pages, or components that need strong visual design. Use web-design-guidelines for review-only audits and frontend-reuse-workflow for reusable-component inventory and contract checks."
---

# Frontend Design

Create a coherent visual system that belongs to the subject, audience, and task. Preserve working product behavior and existing project conventions while making the interface memorable for a defensible reason.

## Establish the direction

1. Identify the page type, audience, primary job, brand signals, supplied references, and accessibility constraints.
2. Classify the work as greenfield, preservation-oriented redesign, or visual overhaul.
3. For a redesign, inspect the current interface before proposing changes. Record its tokens, content hierarchy, reusable patterns, routes, responsive behavior, and signature elements.
4. Form a concise design read: subject, audience, tone, and visual family. Ask one focused question only when materially different directions remain plausible.
5. Define a compact system before coding:
   - Four to six semantic color tokens, including text and surface roles.
   - Display, body, and utility type roles with a deliberate scale.
   - Layout rhythm, content width, spacing scale, and mobile collapse rules.
   - One consistent radius and elevation language.
   - One signature element that carries the visual risk.
   - Appropriate levels of layout variance, motion, and information density.
6. Critique the direction against the brief. Replace any choice that could have been copied unchanged into an unrelated project.

## Work with the existing project

- Inspect the component library, CSS variables, fonts, icons, assets, routes, and dependencies before adding alternatives.
- Reuse the project's design system when it fits. Use an official system only when the product context calls for it and the dependency is present or installation is approved.
- Do not impose a framework, styling library, icon family, or animation package on an existing codebase.
- Keep server-rendered surfaces static where possible and isolate interactive or animated client code.
- Use real content and assets supplied by the project. Mark mock data clearly and never invent customer claims, metrics, testimonials, or product capabilities.

## Make intentional visual choices

- Ground visual motifs in the subject's materials, tools, language, and audience instead of a fashionable template.
- Let typography carry personality. Choose faces and treatments for this brief, then maintain a clear hierarchy and readable measure.
- Use one disciplined palette. Avoid generic AI-purple gradients, automatic warm-cream and terracotta luxury palettes, and arbitrary theme changes unless the brief supports them.
- Treat structure as information. Eyebrows, numbers, dividers, labels, cards, and badges must encode a real distinction or state.
- Spend boldness in one place. Keep surrounding elements quiet enough for the signature element to matter.
- Use cards only when grouping or elevation communicates hierarchy. Prefer spacing, alignment, and restrained dividers for simple grouping.
- Vary section composition when a page has several sections. Avoid repeated equal-card rows, endless image-text zigzags, and decorative micro-labels above every heading.
- Keep UI copy concrete, active, and consistent. Name actions by their outcome and make errors explain what happened and how to recover.

## Compose usable layouts

- Make the primary purpose and action clear in the initial viewport without forcing every page into a centered hero.
- Keep desktop navigation on one line or move secondary items into an appropriate menu.
- Plan typography and media together so headlines, actions, and essential context fit at realistic widths.
- Define the mobile behavior for every multi-column, overlapping, pinned, or asymmetric composition.
- Provide loading, empty, error, disabled, focus, hover, active, and success states when the feature can enter them.
- Keep form labels visible, errors adjacent to their controls, and action labels stable through confirmation messages.
- Use meaningful imagery, real product captures, or clearly labeled placeholders. Do not simulate screenshots with decorative rectangles.

## Use motion with purpose

- Add motion only for hierarchy, feedback, storytelling, or state transition.
- Prefer transform and opacity. Avoid scroll handlers or animation loops that write continuous values into React state.
- Honor `prefers-reduced-motion` and provide a static equivalent for parallax, perpetual motion, and scroll-driven sequences.
- Keep one orchestrated moment stronger than many unrelated effects.
- Reserve layout space for images, fonts, and embeds; lazy-load noncritical heavy media and animation code.

## Preserve redesign contracts

Do not silently change route paths, navigation labels, form field names, analytics hooks, legal or consent copy, accessibility behavior, or established brand assets. Change them only when the user explicitly includes them in scope.

Modernize in this order when preservation matters:

1. Typography and hierarchy.
2. Spacing and rhythm.
3. Color and token consistency.
4. Interaction and motion.
5. Hero or key-section composition.
6. Full structural replacement when the earlier levers are insufficient.

## Preflight

Before delivery, verify:

- The direction is specific to the brief and uses one coherent visual language.
- Every dependency and reusable component choice matches the repository.
- Color, typography, radius, icon, and elevation rules remain consistent.
- The primary action is visible, readable, and not duplicated under competing labels.
- Text and controls meet appropriate contrast, keyboard, focus, and target-size requirements.
- Responsive behavior works at narrow and wide widths without clipping or accidental overflow.
- Loading, empty, error, and success paths are represented where applicable.
- Motion is motivated, performant, and reduced-motion safe.
- Images have dimensions, useful alternative text, and an appropriate loading strategy.
- Visible copy is grammatical, concrete, and free of fabricated facts.
- A redesign preserves all contracts that were outside the approved scope.
- The finished interface has been inspected visually, not judged from source alone.
