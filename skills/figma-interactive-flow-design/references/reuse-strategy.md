# Reuse Strategy

## Inspect before creating

Search in this order:

1. local components and component sets;
2. published or connected libraries;
3. repeated patterns in strong existing screens;
4. related overlays and states;
5. only then, a new reusable component.

Do not create a parallel design system because an existing component is inconvenient. Determine whether a variant, property, wrapper, or composition solves the need first.

## Choose the reuse mechanism

| Difference | Preferred mechanism |
| --- | --- |
| Content only | Instance properties or nested instances |
| Visual or behavioral state | Component variants |
| Optional region | Boolean property or composed subcomponent |
| Size or density | Explicit size/density variant when reused |
| One-off contextual arrangement | Local composition from existing components |
| Repeated full pattern | New canonical component or component set |

Avoid creating a component for a one-off shape with no expected reuse.

## Reuse high-value structures

Prioritize reusable patterns for:

- application shells and navigation;
- page headers and action areas;
- filters, search, and pagination;
- tables, cards, status chips, and empty states;
- form fields, selectors, uploaders, and validation;
- tabs and local state containers;
- modals, drawers, confirmations, and result feedback;
- audit history, timelines, and approval steps.

## Reuse overlays once

Create a canonical overlay when structure and behavior repeat. Change title, data, options, or contextual identifiers through instance properties or nested content. Link every caller to that canonical overlay or its variant.

Do not duplicate an overlay per record, row, role, or entry point unless the workflow or permissions materially differ.

## Model local page states

When the page shell remains stable and only local content changes:

- keep one page identity;
- use a component set or clearly grouped sibling states;
- retain the same title, navigation, and persistent actions;
- change only the tab-owned or state-owned content;
- connect the control with a local state transition rather than unrelated page navigation.

## Name for maintenance

Use semantic names such as:

```text
C/AppShell
C/DataTable
C/OrderStatusTabs
C/RecordEditor
C/ApprovalDialog
State/Empty
State/PermissionDenied
```

Name variants by properties such as `state`, `tab`, `size`, `status`, or `mode`. Avoid names tied to temporary screen coordinates or a single demo record.
