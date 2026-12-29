---
name: codex-memory-guard
description: Interpret Codex Desktop RAM and duplicate MCP process reports. Use when checking whether a cleanup reduced resident memory while preserving working connections.
---

# Codex Memory Guard

Work in the main conversation. Delegation can increase usage. Require approval for the proposed agent count and scope before delegating, and ask again before expanding that scope. This diagnostic normally needs no delegation.

## Choose the evidence

Use a supplied aggregate report directly. This guide works without an installation when the report is already available. Keep local paths, configuration, process arguments, environment values and logs private.

For a fresh reading, use the local [Codex Memory Guard](https://github.com/DZRWorks/codex-memory-guard) runtime if installed. The guide does not bundle executable code. Verify the installed folder has a `.codex-plugin/plugin.json` naming `codex-memory-guard` and the matching script. From that folder, run `python -I -B scripts/codex_memory_guard.py audit --share` with Python 3.11 or later. Avoid same-named scripts in an unrelated checkout. If the runtime is unavailable, identify the missing measurement and link the [native setup](https://github.com/DZRWorks/codex-memory-guard#native-codex-installation).

A diagnostic request leaves configuration and processes unchanged. The presence of duplicates alone does not justify installation, tool termination or a launcher rewrite.

## Read an aggregate report

- Establish the platform and scope. On Windows, `codex_tree.private_ws_gb` describes private resident pages. Working set includes shared pages. Commit is a separate allocation measure. On Linux and macOS use RSS for resident memory and keep virtual address space separate.
- Compare `mcp_summary.total_waves` with `unique_servers`. Each wave represents a detected process group. Duplicate counts can include live connections. The duplicate footprint overlaps the full tree, so adding the two inflates the estimate.
- When reviewing a running Windows monitor, check `watch status --json` from the same runtime locally. Confirm the latest cycle belongs to the live watcher. A previous cleanup can remain in the status after a later check skipped trimming. Report the time of the actual trim separately.
- Compare the same processes immediately before trimming, while idle and after reuse. Distinguish a measured change from an estimate. Where available, report committed memory, system availability and whether a harmless follow-up tool call succeeded. If the original processes were replaced, report that break in the comparison.

## Example

An idle tool measured 51.21 MiB before a trim, 0.02 MiB one minute later and 15.85 MiB after four calls. The observed difference after reuse was 35.36 MiB. In [that controlled run](https://github.com/DZRWorks/codex-memory-guard/releases/tag/v2.3.7) the pressure signal was simulated, commit was unchanged at the trim and all three original tools answered. A single working-set decrease cannot establish sustained system-wide savings.
