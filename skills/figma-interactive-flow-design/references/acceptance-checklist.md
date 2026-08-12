# Acceptance Checklist

## Scope and evidence

- [ ] Target file, page, platform, and mutation boundary are known.
- [ ] Existing design was inspected before changes.
- [ ] Strong reference screens and reusable assets were identified.
- [ ] The final report contains direct links or node identifiers when available.

## Information architecture

- [ ] Primary navigation matches the project's role and scope.
- [ ] Page titles, hierarchy, and active states are consistent.
- [ ] Local content switching preserves the required page context.
- [ ] Pages, overlays, and local states are visually distinguishable.

## Interaction

- [ ] Every meaningful control has a specific outcome or documented intentional no-action state.
- [ ] No control uses a generic completion placeholder in place of the real result.
- [ ] Tabs, navigation, buttons, selectors, pagination, overlays, and links follow the interaction contract.
- [ ] Every overlay can complete, cancel, close, or explicitly block according to policy.
- [ ] Submission changes visible data, status, history, counts, or next actions.
- [ ] Destructive and sensitive actions follow the project's confirmation policy.

## Flow coverage

- [ ] Every required user goal has a discoverable entry.
- [ ] Main, alternate, validation, cancellation, failure, permission, empty, and terminal states are covered where applicable.
- [ ] Every flow has an understandable exit or continuation.
- [ ] No branch ends in an unexplained dead end.
- [ ] Shared branches connect to canonical reusable assets.

## Reuse and maintainability

- [ ] Existing components and styles were reused where appropriate.
- [ ] Repeated structures are components rather than detached copies.
- [ ] State differences use variants when practical.
- [ ] Repeated overlays exist once per meaningful structure.
- [ ] Component, variant, layer, and flow names are semantic.

## Visual quality

- [ ] Layout, spacing, typography, color, density, radius, and control sizes match the intended design language.
- [ ] Content is realistic and understandable without verbal explanation.
- [ ] Forms, tables, overlays, and states have clear hierarchy.
- [ ] Screenshots show no clipping, overflow, overlap, missing backgrounds, or accidental off-canvas content.
- [ ] Active, selected, disabled, validation, and result states are visually clear.
- [ ] Basic readability, contrast, target size, and focus expectations are considered.

## Completion gate

Do not declare completion until all blocking items pass. Report any intentionally deferred or tool-limited item with its location, impact, and recommended next action.

For measurable audits, report counts when possible:

```text
screens inspected:
flows covered:
interactive controls:
connected controls:
intentional no-action controls:
invalid destinations:
missing states:
duplicate reusable patterns:
visual defects remaining:
```
