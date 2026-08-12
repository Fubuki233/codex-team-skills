# Figma Tool Workflow

## Tool prerequisites

Treat foundational Figma skills as mandatory adapters, not optional reading.

| Work type | Load before acting |
| --- | --- |
| Inspect or edit through `use_figma` | `figma:figma-use` |
| Generate application layouts | `figma:figma-use` and `figma:figma-generate-design` |
| Build tokens, components, or variants | `figma:figma-use` and `figma:figma-generate-library` |
| Work in FigJam | `figma:figma-use` and `figma:figma-use-figjam` |
| Generate diagrams | `figma:figma-generate-diagram` before every diagram call |
| Create a Figma file | `figma:figma-create-new-file` before every create-file call |

Announce the loaded skill and why it applies before it causes an action or pause.

## Use the read-decide-write-verify cycle

### Read

1. Resolve the current Figma file, page, selection, and editor type.
2. Inspect the node tree at a scope large enough to understand hierarchy but small enough to avoid noisy output.
3. Inspect representative screens, shared components, component sets, styles, variables, and prototype reactions.
4. Render screenshots for visually important screens; node metadata alone is not visual evidence.
5. Record stable node identifiers needed for later verification.

If the target can be discovered from Figma context, discover it instead of asking the user. Ask only when multiple plausible targets would materially change the result.

### Decide

Before writing, define:

- the approved mutation boundary;
- the project interaction contract;
- the reuse map;
- the flow coverage matrix;
- the batch being implemented;
- the verification evidence expected from that batch.

### Write

1. Change the smallest coherent scope.
2. Reuse components and styles by identifier whenever possible.
3. Name components, variants, layers, and flows semantically.
4. Create realistic content sufficient to explain the interface.
5. Connect reactions only after destinations and reusable states exist.
6. Avoid giant one-shot mutations that are difficult to inspect or recover.
7. Preserve unrelated user work and existing local changes.

### Verify

After each batch:

1. Re-read changed nodes and reactions.
2. Render the affected screens or components.
3. Compare visual output with the intended hierarchy and existing design language.
4. Count missing, invalid, or generic interactions.
5. Repair issues before starting the next batch.

## Handle failures safely

- On an ambiguous selection, re-read context and narrow the target.
- On a partial write, inspect actual resulting nodes before retrying.
- On a tool timeout, do not assume failure or success; query the resulting state.
- On unsupported behavior, model the closest honest prototype behavior and report the limitation.
- Do not delete duplicate-looking user work until its role and references are known.
- Do not claim visual correctness without a rendered preview.

## Finish with evidence

Provide direct links or node identifiers, the components reused or created, the interaction policies applied, and the checks performed. Distinguish verified facts from inferred behavior.
