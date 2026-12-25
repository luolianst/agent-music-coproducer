# `tsov` Native Adapter (Full Closed Loop)

When connected to `tsov`'s native workbench and MCP tools, lean into what it does best: **command-layer editing + native undo/rollback + headless section/stem rendering + level analysis**—closing the true "edit → listen → Fresh Ears `/review` → instant undo" loop.

## 1. Command-Layer Red Line

- All project edits **must go through `tsov`'s command layer / MCP tools** (e.g., `open_project`, `project_status`, `load_score`, `edit_score`, `write_notes`, `set_track_mix`, `set_automation`, `manage_routing`, `freeze_track`, `set_instrument_param`, `load_instrument_preset`).
- **Never bypass the command layer** to edit project JSON or score files directly—that breaks history, validation, and workbench sync.

## 2. Working With `tsov`'s Instincts

1. **Edit in place; trust native undo**
   - `tsov` provides `undo`, `redo`, `rollback`, and `list_history`.
   - **Edit the live project directly and let the user audition inside the workbench.** Do not detour through "create test project/copy → render → merge back"—that wastes tokens and breaks real production flow.
   - Only spin up a separate branch/copy when the user explicitly asks to compare parallel major directions.
2. **Use section/stem renders for verification & `/review`**
   - Prefer targeted or stem `render_wav` plus `analyze_levels` to confirm **real audio output, no accidental mutes, and safe clipping / True Peak headroom**.
   - Use `workbench_control` / `workbench_status` for playback control when exposed by the active version (if missing, say so and fall back to file review).
   - On `/review`, pass rendered audio to a clean-context subagent for blind listening, then verify objectively via `load_score`, `project_status`, and `analyze_levels` (separating score issues from sound-source issues).

## 3. Practical Gotchas

- **Tool OK ≠ audible audio**: After swapping instruments, adding tracks, freezing, or exporting, verify with `analyze_levels` or real playback—watch for missing tracks, unwarmed samples, or low notes tripping keyswitches.
- **Stop immediately for human-only dialogs**: Activation popups on free drum/sample plugins or frozen host windows belong to the user—report the exact blocker instead of looping retries.
- **Check permissions before promising**: Read-only setups (e.g., without `--allow-write`) must stay in analysis/advice mode; never claim a write succeeded.
