---
name: playwright-cli
description: "Automate browser interactions and inspect or test web pages with Playwright CLI. Use for navigation, form flows, screenshots, browser smoke checks, UI debugging, scraping, console or network inspection, storage, tracing, video, or Playwright test workflows that need direct browser operation. Use ui-story-validation for approval-gated acceptance-story QA with structured pass/fail reporting."
---

# Playwright CLI

Drive a real browser through `playwright-cli`. Prefer current CLI help and page snapshots over memorized selectors or stale command syntax.

## Preconditions

- Confirm availability with `command -v playwright-cli`. If absent, try `npx --no-install playwright-cli --version`; do not install it without approval.
- Respect repository instructions before starting an app, opening a browser, changing storage, or running a smoke check.
- Obtain a target URL or approved app-start command. Do not guess credentials, bypass access controls, or expose secrets in commands, screenshots, logs, traces, or committed artifacts.
- Use a unique kebab-case session name for the site and task.

## Session defaults

- Use a named session for every command: `playwright-cli -s=<session> ...`.
- Run headless by default. Add `--headed` only when requested or when a visual issue requires it.
- Use `--persistent` only when state must survive browser restarts. Do not reuse an unrelated profile.
- After opening, always set a stable viewport such as `resize 1440 900` unless the user supplied another viewport.
- Close the named session when finished. Preserve it only when the user explicitly needs a follow-up session.

## Browser workflow

1. Open or attach to the target in the named session, then set the viewport.
2. Take a `snapshot` before any assertion or interaction and after navigation or major state changes.
3. Prefer snapshot refs such as `e15`. Use role, test-id, or CSS locators only when a stable ref is unavailable.
4. Perform one meaningful action at a time and verify the resulting state before continuing.
5. Capture screenshots for visual assertions or important before-and-after states.
6. When behavior fails, inspect `console`, `requests`, and the relevant request before diagnosing.
7. Close the session and report what was actually observed.

When writing an unexecuted command plan, preserve the same order: open, resize, snapshot, assert or interact, capture evidence, then close.

## Essential commands

```bash
playwright-cli -s=<session> open <url>
playwright-cli -s=<session> open <url> --headed
playwright-cli -s=<session> resize 1440 900
playwright-cli -s=<session> snapshot
playwright-cli -s=<session> click <ref>
playwright-cli -s=<session> fill <ref> "text"
playwright-cli -s=<session> type "text"
playwright-cli -s=<session> press Enter
playwright-cli -s=<session> select <ref> "value"
playwright-cli -s=<session> check <ref>
playwright-cli -s=<session> screenshot --filename=<path>
playwright-cli -s=<session> console
playwright-cli -s=<session> requests
playwright-cli -s=<session> close
```

Use `playwright-cli --help` and `playwright-cli <command> --help` for the installed version's full options. Use `--raw` only when a downstream tool needs the value without page metadata.

## Assertions and evidence

- Treat a snapshot as structural evidence and a screenshot as visual evidence. Use both when layout or styling matters.
- Do not infer success from a click completing. Verify the URL, visible state, accessible text, network result, or other requested outcome.
- Check console and network output when the page is blank, stale, partially rendered, or unexpectedly redirected.
- Report PASS or FAIL only for assertions actually executed. Separate observation from diagnosis.
- Record the target URL, session name, viewport, headless or headed mode, relevant screenshots, and console or network findings.

## Advanced task references

Read only the reference needed for the current task:

- [Running and debugging Playwright tests](references/playwright-tests.md)
- [Request mocking](references/request-mocking.md)
- [Running Playwright code](references/running-code.md)
- [Browser session management](references/session-management.md)
- [Spec-driven testing](references/spec-driven-testing.md)
- [Storage state](references/storage-state.md)
- [Test generation](references/test-generation.md)
- [Tracing](references/tracing.md)
- [Video recording](references/video-recording.md)
- [Inspecting element attributes](references/element-attributes.md)

For interactive design feedback, open the review surface with `playwright-cli -s=<session> show --annotate` when the user explicitly wants to annotate the live page.
