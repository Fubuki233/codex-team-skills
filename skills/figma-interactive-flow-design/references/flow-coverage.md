# Flow Coverage

## Model each user goal

Describe a flow with these fields:

| Field | Meaning |
| --- | --- |
| Actor | User or role performing the task |
| Goal | Observable outcome the actor needs |
| Entry | Navigation item, link, notification, record, or external trigger |
| Preconditions | Permission, data, status, or prior step required |
| Inputs | Fields, files, choices, filters, or selected records |
| Actions | User decisions and system transitions |
| System response | Visible state, data change, validation, or message |
| Exit | Completed, cancelled, failed, deferred, or returned state |
| Continuation | Next available task or downstream owner |

Do not treat a collection of disconnected screens as a flow.

## Cover relevant paths

For every goal, decide whether each path is applicable:

- normal completion;
- alternate valid choice;
- validation error;
- cancellation or close;
- system or network failure;
- permission restriction;
- empty or unavailable data;
- disabled or terminal state;
- draft, pause, resume, or retry;
- downstream handoff or approval;
- audit or history visibility.

Model only meaningful states. Do not create decorative variants that do not help explain behavior.

## Build a coverage matrix

Use this template before implementation:

| Flow | Entry | Main screens/states | Operations | Alternate/error states | Exit/result | Reused assets | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |

Allowed status values:

- `planned`
- `partially-covered`
- `covered`
- `blocked`
- `not-applicable`

## Define a complete flow

A flow is complete only when:

1. the entry is discoverable;
2. required information is visible or collectible;
3. every decision has a defined response;
4. validation and error behavior preserve useful context;
5. the user can complete, cancel, or safely exit;
6. the result is visible in the relevant data or status;
7. the next task or terminal state is understandable;
8. reusable branches connect to one canonical component or destination.

## Organize the canvas

Group frames by user goal, actor, product area, or another explicit project rule. Keep primary sequence readable from a consistent direction. Place alternate and error branches close to the step that triggers them. Connect shared pages or overlays instead of duplicating them.

Use one Flow or tab per business goal only when the project profile chooses that organization rule. Do not assume it for every product.
