# Visual Quality

## Learn the existing visual language

Select two or three strong existing screens as references. Extract:

- application shell and content width;
- grid, spacing, alignment, and density;
- typography hierarchy and writing style;
- color roles, surfaces, borders, shadows, and radii;
- navigation, table, form, card, overlay, and status patterns;
- icon style and control sizing;
- responsive or viewport behavior.

Extend these patterns unless the user explicitly requests a redesign. Do not infer the design system from a single weak or anomalous screen.

## Use realistic content

- Use field labels, option values, statuses, dates, names, amounts, identifiers, and messages that explain the task.
- Avoid lorem ipsum, repeated placeholder rows, "content area", "operation completed", and unnamed buttons.
- Include enough data variety to reveal alignment, truncation, wrapping, status color, and action behavior.
- Keep demo content domain-neutral only when no business context exists; otherwise use the user's supplied domain.

## Review hierarchy

Verify that users can identify, in order:

1. where they are;
2. what the current object or task is;
3. its status and important context;
4. the primary action;
5. supporting actions and information;
6. validation, warning, or next-step feedback.

Use emphasis intentionally. Do not make every card, button, or label visually dominant.

## Review common surfaces

### Lists and tables

- Align data by type and preserve scannability.
- Keep row actions discoverable without overwhelming the table.
- Represent filters, empty results, pagination, selection, loading, and failure when applicable.

### Forms

- Group fields by user decision rather than database structure.
- Distinguish required, optional, read-only, disabled, and derived values.
- Show helper text and validation near the affected field.
- Keep primary submit and cancel behavior clear.

### Overlays

- Keep the title, purpose, close behavior, and primary action visible.
- Size the overlay to the task; do not force long complex work into a small modal.
- Ensure content and action areas do not clip or overflow.

### States

- Make empty, loading, failure, permission, disabled, success, and terminal states visually distinct.
- Include the next useful action when recovery or continuation is possible.

## Render and inspect

Inspect screenshots at the intended viewport and at a zoom that reveals both hierarchy and detail. Check:

- clipping and overflow;
- overlapping layers;
- inconsistent spacing or alignment;
- unreadable text or contrast;
- truncated labels and data;
- accidental transparent or missing backgrounds;
- detached overlays or off-canvas content;
- inconsistent active, hover, selected, disabled, and focus states.

Do not approve visual quality from layer properties alone.
