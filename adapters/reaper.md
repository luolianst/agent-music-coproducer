# REAPER Adapter (Script / MCP Closed Loop)

Among traditional commercial DAWs, REAPER comes closest to a full Agent closed loop thanks to its official ReaScript Lua/Python API and community bridges such as `reaper-mcp`.

## 1. Probe the Bridge Before Promising

On entering a REAPER session, verify what actually works right now:

- **ReaScript / MCP bridge connected with read/write**: Follow the in-place discipline below.
- **No bridge or read-only access**: Fall back cleanly to `adapters/generic-daw.md` (audio co-creation mode). Never invent commands you cannot run or claim edits happened.

## 2. In-Place Undo Discipline

- REAPER has a rock-solid undo stack, but external scripts must cooperate: **wrap every scripted write to tracks, MIDI, envelopes, or parameters inside explicit `Undo_BeginBlock()` / `Undo_EndBlock(desc, -1)` pairs.** Especially in persistent or `defer` scripts, unclosed undo blocks break one-step rollback.
- **Lock the target project tab**: Confirm the active project reference matches the intended song before batch changes—never mutate another open tab by mistake.
- **Respect locks & audible changes**: Keep asking before touching hard-locked parts, swapping instruments, freezing/muting tracks, or changing overall mix balance.

## 3. Verify Rendered Files on Disk

- Setting render options and firing a render Action returning "success" **does not prove writing finished or every plugin produced audio**.
- After rendering, verify the target file exists with an updated timestamp, expected duration, non-silent signal, and no unexpected clipping.
- If a sample library has not finished loading or shows an unlock dialog, hand it to the human instead of retrying blindly.

## 4. Save Context Tokens

- Large `.rpp` project files embed huge plugin state blobs—**never dump the entire `.rpp` into context**.
- Query only the needed tracks, time selection, MIDI, or FX summaries via script/tool. Export short local clips for user auditions or clean-context `/review`.
