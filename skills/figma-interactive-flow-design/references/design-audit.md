# Design Audit

## Build the inventory

Inspect enough of the existing file to answer these questions before proposing changes.

### Structure

- What pages, sections, flows, frames, and start points exist?
- Which screens represent primary destinations, child tasks, local states, overlays, or documentation?
- Which role, platform, viewport, or business area owns each screen?

### Interface

- What global and local navigation patterns exist?
- Which screens best demonstrate the intended visual language?
- What table, form, card, filter, tab, status, overlay, and feedback patterns already exist?
- What variables, styles, components, and component sets are reusable?

### Interaction

- Which controls have reactions?
- Which controls have incorrect destinations or reaction types?
- Which controls intentionally have no reaction?
- Which overlays cannot close or complete?
- Which local switches replace too much context?
- Which flows have no entry, no exit, or no observable outcome?

### Content and states

- Are labels, data, options, errors, and confirmation messages specific enough to understand the task?
- Are loading, empty, validation, success, failure, disabled, and permission states represented where needed?
- Are business-critical fields and decisions visible?

## Classify findings

Use these categories:

- **Missing**: a required page, state, control, field, reaction, or outcome does not exist.
- **Incorrect**: behavior contradicts the control's semantic role or project policy.
- **Incomplete**: the main path exists but alternate, closing, validation, or terminal behavior is absent.
- **Duplicate**: the same reusable structure is implemented more than once without a valid reason.
- **Inconsistent**: hierarchy, spacing, language, component usage, or interaction differs from the established system.
- **Ambiguous**: the user cannot predict what a control will do or understand the resulting state.
- **Dead end**: a flow starts but cannot be completed, cancelled, resumed, or exited.

Assign impact as blocking, high, medium, or low. Prioritize flow blockers and misleading behavior over cosmetic cleanup.

## Produce the audit output

Use a compact table:

| Location | Element | Finding | Evidence | Expected behavior | Reuse candidate | Priority |
| --- | --- | --- | --- | --- | --- | --- |

Then summarize:

- existing screen and flow inventory;
- strongest reference screens;
- reusable assets;
- missing coverage;
- interaction policy conflicts;
- recommended implementation order.

Do not modify the design when the user asked only for an audit or plan.
