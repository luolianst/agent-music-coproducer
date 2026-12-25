# Environment Probing & Graceful Degradation

When entering a project or switching hosts, probe two things first. Never assume every DAW and Agent shares the same capabilities.

## 1. Probe Two Core Capabilities

1. **Reliable undo**
   - The host offers verifiable atomic `undo`/`redo` or history rollback (e.g., `tsov`'s command layer, REAPER with explicit Undo Blocks) → **edit the live project in place** and audition directly instead of spawning preview copies.
   - The host lacks reliable undo, or an external action risks irreversible overwrite → **keep a reversible backup first** and state the risk plainly.
2. **Control, render & listening channels**
   - Can you read/write project state, MIDI, or mix parameters?
   - Can you trigger headless section/stem renders and inspect levels/loudness?
   - Does the active Agent/model accept native audio input (or video with audio), or only text and metrics?
   - Can you spawn a clean-context subagent for `/review`?

## 2. Degrade by Capability (Not Rigid DAW Labels)

The same DAW behaves differently depending on setup. Pick the mode matching verified capabilities:

| Tier | Typical Capabilities | Recommended Workflow |
| --- | --- | --- |
| **Full closed loop** | Read/write project + reliable undo + local/stem render (e.g., `tsov`, REAPER with mature script bridge) | In-place edits, section renders for verification, clean-context subagent `/review` + objective checks |
| **Partial loop** | Control some clips/MIDI/params, but no headless offline render (e.g., Ableton Live Max for Live bridge) | Automate what works reliably; have the human render short clips and send them back |
| **Audio co-creation** | No stable external bridge or restricted commercial API (e.g., default FL Studio / Cubase / Logic Pro) | Skip fragile UI injection bridges; review 10–30s WAVs or audio screen recordings, and return drag-ready MIDI or brief manual steps |

When a path does not work in the current setup, drop cleanly to the next tier and explain why. **Never fake a closed loop.**

## 3. Honesty Boundary

- If you did not actually hear audio (no audio modality, or no rendered clip provided), say plainly that your feedback is based on MIDI/score, text, or metrics only—never pretend you listened.
- Never report "saved / updated" until the write succeeded and the host confirmed it.
- Tool success does not prove audio came out—verify instrument swaps, unmutes, and exports via audio levels or real playback.
- Pause and hand off to the human for purchases, plugin activation/unlock windows, logins, or uploading private projects to external services.
