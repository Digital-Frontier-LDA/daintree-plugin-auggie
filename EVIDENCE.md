# Auggie — admission evidence, checked 2026-12-12 UTC

Scope: this is the evidence and hold record for the `digitalfrontier.auggie` plugin draft. No executable was downloaded or run, and no vendor behavior beyond the listed documentation is claimed anywhere in this plugin.

## What is established

1. **Vendor identity.** <https://www.augmentcode.com/product/cli> identifies the Auggie CLI and the npm package `@augmentcode/auggie`. The registry record <https://registry.npmjs.org/@augmentcode%2fauggie/1.2.3> names the executable `auggie` (`auggie-v2.mjs`); this draft pins that package at 1.2.3. No source revision or independent attestation is provided in that registry record.

2. **Ordinary documented forms** (<https://docs.augmentcode.com/cli/reference>; corroborated by the official wrapper repo <https://github.com/augmentcode/auggie/blob/main/README.md>):
   - Bare `auggie` is the interactive TUI.
   - A plain positional instruction is the first interactive prompt — this is what the interactive form `["{prompt}"]` encodes, and why a bare launch with no prompt stays exactly `auggie`.
   - `--print` plus a positional instruction is the one-shot headless form — the headless form `["--print", "{prompt}"]`, with the `exits-after-reply` caveat.

3. **Prompt handling.** Daintree replaces the `{prompt}` placeholder with the prompt quoted as one argv argument, added after the agent's own arguments. A prompt with no content after trimming (absent or whitespace-only) drops the placeholder entirely: in both modes the launch projects the bare `auggie` command, and the entire `--print` form applies only when a trimmed prompt exists. No literal separator is invented here, and no native exact-parsing claim is made.

4. **Attachments are not inert.** The vendor documentation explicitly includes `@file` and `@image` as attachments, so any prompt that could be read as an attachment is held rather than treated as plain text.

## What is deliberately out of scope

- The vendor's `--continue` (latest session), `--resume` (a session chooser) and `--session PATH` (a named session file) are each mentioned distinctly and kept out of automatic Daintree resume: there is no stable capture, quit output or safe runtime continuity proof for any of them, and a plugin agent's conversation is never described as surviving a project-folder move. This plugin therefore declares no `resume` block.
- Model, route, detection, cancellation, MCP, permission and indexing options are not declared: no `detection`, no `permissionBypassArgs`, no `launchMcp`, and no automatic approval, indexing or permission flags. Launch does not claim zero indexing, a vendor route, local-only processing, any elevated mode, detection, cancellation or MCP.
- `executableNames` is `[]`, so no command form other than the bare `auggie` on `PATH` is promoted for pane detection.
- No private workspace testing, environment, links or credentials are used or implied.

## Holds (offline admission, policy only)

Each entry below is a **policy hold at offline admission**: it records that a launch is not admitted here, for lack of vendor-documented behavior. A hold is not an observation of a Daintree rejection or a CLI rejection; no host or CLI was exercised, and nothing here is evidence that Daintree or the CLI rejects any of these launches.

| Prompt (placeholder values) | Mode | Reason for the hold |
| --- | --- | --- |
| A lone dash-leading token (option-like) | interactive and headless, exact projections recorded | The vendor docs do not establish how the parser treats a lone option-like positional; Daintree's quoting makes it one argument, but the parser's decision is not documented. Offline-only. |
| A literal `--` terminator | interactive and headless, exact projections recorded | No literal separator is invented by this plugin, and a lone `--` has no documented meaning here. Offline-only. |
| Command-like text (a prompt that merely looks like a command line) | interactive | Not established in the vendor docs. |
| A leading `@` attachment (`@file`, `@image` style) | interactive | Vendor documentation treats these as attachments, so the prompt cannot be treated as inert text. |
| A headless launch with no prompt (exact or whitespace-only) | headless | The entire `--print` form applies only when a trimmed prompt exists, so the launch projects the bare `["auggie"]` argv and the degenerate headless launch is held. |
| Workspace or indexing behavior | any | Not asserted by this admission; no indexing or workspace options are declared. |
| Exact resume holds | any | Covered by the out-of-scope section above: no `resume` block is declared, so automatic resume relies on nothing the vendor docs do not already establish. |

The caller-suffix boundary is stated, not held: any arguments an `agent.launch` caller appends land exactly after the `initialPromptForm` entries, as distinct arguments after the prompt. [`fixtures/launch-v1.json`](./fixtures/launch-v1.json) records the argv this produces for the positive cases and marks each held case.
