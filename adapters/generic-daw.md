# Generic DAW Adapter (Audio Co-Creation Mode)

For FL Studio, Cubase, Logic Pro, Ableton Live, or any DAW without a full native closed-loop bridge, **do not force fragile third-party UI injection bridges**. Rely on modern native audio/video listening and act as **"the co-producer sitting beside you + Fresh Ears `/review` + diagnostic partner."**

## 1. Standard Co-Creation Loop

1. **The creator stays inside their familiar DAW**, keeping full plugin access, muscle memory, and feel.
2. **Send back an listenable clip**: After an edit, export a 10–30s WAV of the target range (or record a short screen clip with audio) and describe the intended vibe plus what feels off.
3. **Listen & diagnose**:
   - Stay focused on the local spot being tuned; call out local hard conflicts bluntly.
   - When `/review` is called, follow `workflows/review.md` (clean-context blind listen + objective checks).
4. **Return lightweight, drop-in artifacts**:
   - For new or revised parts, prefer **drag-ready MIDI clips** (labeled with BPM, starting bar, and target instrument role) or **1–3 concise manual steps**.
   - Skip walls of abstract theory, and never invent menu paths or plugin buttons you have not verified.

## 2. Quick Tip for Better Clips

- When A/B testing two versions, keep **identical start/end bars, export method, and matched loudness**.
- If one sound gets buried or feels weird inside the mix, adding a quick **solo clip** of that track cuts diagnosis time in half.
- Save a quick versioned backup (`Save New Version`, etc.)—cross-tool collaboration has no automatic cross-session undo.

## 3. Gradual Takeover (If a Mature Bridge Exists)

If the user already runs a mature, properly licensed bridge (e.g., REAPER ReaScript MCP or Ableton Live Max for Live MCP):
- Probe each capability individually (read/write, Undo Block, params, headless render);
- **Automate only what works reliably** and leave missing pieces to the human (e.g., edit clips in Ableton while asking the user to bounce short audio clips).
- Keep the exact same thin 4 boundaries from `SKILL.md`: ask before touching locks or audible balance, and edit in place whenever undo is trustworthy.
