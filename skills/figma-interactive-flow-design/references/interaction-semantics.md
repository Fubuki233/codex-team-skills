# Interaction Semantics

## Separate invariants from project policy

Apply these invariants everywhere:

- Give every meaningful control a predictable, specific outcome.
- Preserve the user's context for local content changes.
- Use the same control pattern for the same semantic action.
- Provide a way to complete, cancel, close, recover, or understand every initiated task.
- Document intentional no-action states such as active, disabled, unavailable, or decorative controls.
- Show the real resulting state instead of generic placeholder feedback.

Configure these per project:

- which controls may navigate;
- whether details open as pages, drawers, or modals;
- whether tabs are local state or routed navigation;
- which tasks require confirmation;
- overlay size and dismissal behavior;
- navigation hierarchy and role visibility;
- save, draft, approval, and destructive-action policies.

## Define the interaction contract

For each control family, record:

| Control family | Semantic role | Allowed outcomes | Preserved context | Closing or return path |
| --- | --- | --- | --- | --- |
| Primary navigation | Change primary workspace | Navigate | Optional | Active navigation state |
| Secondary navigation | Change module or subsection | Navigate or local switch, by policy | Usually | Active section state |
| Tab | Change sibling content in the current context | Local state or component variant | Required | Active tab state |
| Button | Execute a named action | State change, overlay, subflow, or approved navigation | By action | Result, cancel, or return |
| Selector | Choose a value | Menu, popover, overlay, or inline expansion | Required | Selected value or cancel |
| Pagination | Change the visible data slice | Local data state | Required | Active page state |
| Modal | Complete a short focused task | Submit, cancel, close, validation | Parent remains | Close or result |
| Drawer | Review or edit contextual information | Submit, cancel, close, nested action | Parent remains | Close or result |
| Link | Open a known destination | Navigate or external open | Not required | Destination navigation |

## Apply control-specific rules

### Tabs

- Keep page identity, shell, title, and relevant filters stable when switching local tabs.
- Change only the content and states owned by the tab.
- Never use a tab to open an unrelated overlay.
- If selecting the item changes the primary route or task, model it as navigation rather than disguising it as a local tab.
- Represent tab states with component variants when practical.

### Buttons

- Name the button after the outcome: create, assign, approve, export, submit, retry, cancel.
- Connect it to a specific destination, overlay, state transition, or result.
- Show validation at the field or form level before success.
- For destructive, irreversible, financial, permission-sensitive, or bulk actions, require an explicit project policy and confirmation pattern.

### Overlays

- Use a modal for short focused input or confirmation.
- Use a drawer when retaining parent context materially helps review or editing.
- Use a full page for long, complex, independently addressable tasks.
- Provide close and cancel behavior unless the project explicitly requires a blocking step.
- Reuse one canonical overlay for repeated structure; feed contextual content through instances or properties.

### Results

- Change visible data, status, counts, audit history, or next actions after submission.
- Use a success message only as supporting feedback, not as the sole representation of the result.
- Provide actionable failure states: cause, affected input, preserved data, and recovery action.

## Resolve ambiguity

When a project contains conflicting patterns, prefer the pattern used consistently by the strongest existing screens. If the choice changes information architecture or workflow meaning, stop and ask for a project policy decision before broad implementation.
