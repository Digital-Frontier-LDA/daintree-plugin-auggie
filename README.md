# Auggie

A Daintree plugin that teaches Daintree about the [Auggie CLI](https://www.augmentcode.com/product/cli) (npm package [`@augmentcode/auggie`](https://registry.npmjs.org/@augmentcode%2fauggie) 1.2.3), so it can be launched from Daintree as a named agent.

## What it contributes

One agent, `auggie`, declared in [`plugin.json`](./plugin.json) with the `agent:register` capability and user scope (the manifest declares no `scope`). Daintree looks the bare command `auggie` up on `PATH` only; this plugin declares no native paths and no npm package locator, so the CLI must already be installed and on `PATH`.

Two launch forms, declared through `initialPromptForm`:

- **Interactive** — `auggie [prompt]`, the CLI's ordinary documented prompt form: a bare launch opens the TUI, and a prompt is added as a single trailing positional argument in the vendor's ordinary documented form.
- **Headless** — `auggie --print [prompt]`, the vendor-documented one-shot form; it answers and exits, so the form carries the `exits-after-reply` caveat.

A prompt with no content after trimming (absent or whitespace-only) drops the placeholder entirely: in both modes the launch projects the bare `auggie` command, and the entire `--print` form applies only when a trimmed prompt exists. Daintree quotes the prompt into one argument; no literal separator is invented here, and the exact behavior of the CLI's parser for positional edge cases (a prompt that looks like an option, a literal `--`, command-like text) is not asserted. What is documented is in [EVIDENCE.md](./EVIDENCE.md); what is deliberately out of scope is there too.

## What it does not declare

- **No resume block.** The vendor's `--continue` (latest), `--resume` (a chooser) and `--session PATH` (a named session file) are all out of scope, with no stable capture or safe runtime continuity proof; Daintree's automatic resume therefore relies only on what this plugin declares, which is nothing.
- **No detection, permission, MCP, model or routing options.** No `detection`, `permissionBypassArgs`, `launchMcp`, or model/route/detection/cancellation options are declared, and no automatic approval, indexing or permission flags are passed.
- **No `executableNames`.** The declaration sets `executableNames: []`, which claims no bare process names for pane promotion; other command forms are not promoted.
- **No workspace or indexing options** of any kind.

## The CLI

This plugin registers the agent; it does not install anything, declares no `nativePaths` and no npm package locator, and leaves installing and locating the CLI to the user's own `PATH`. Vendor identity:

- Product: <https://www.augmentcode.com/product/cli>
- npm package `@augmentcode/auggie` (pinned to 1.2.3 for this draft): <https://registry.npmjs.org/@augmentcode%2fauggie/1.2.3>
- CLI reference: <https://docs.augmentcode.com/cli/reference>
- Wrapper repository: <https://github.com/augmentcode/auggie/blob/main/README.md>

## Files

- [`plugin.json`](./plugin.json) — the manifest: one agent contribution, `agent:register` only.
- [`icons/auggie.svg`](./icons/auggie.svg) — the agent mark, drawn monochrome for Daintree's icon mask.
- [`fixtures/launch-v1.json`](./fixtures/launch-v1.json) — inert launch fixtures: placeholder argv examples for the ordinary, whitespace and quotation cases, and the held edge cases. Nothing in the fixtures is real data and nothing is ever sent to a real CLI or host.
- [`EVIDENCE.md`](./EVIDENCE.md) — what the vendor documentation does and does not establish, and the holds.
