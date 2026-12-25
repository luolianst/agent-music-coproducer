# Zero-Cost Smoke Test Checklist

Use this quick checklist to confirm `agent-music-coproducer` actually shapes your Agent's behavior instead of sitting idle as prose.

> Run it on a **throwaway 8–16 bar sketch**, never on a live song under deadline.

## 1. Kickoff & Asset Role

- **Test**: Hand the Agent an 8–16 bar hum or hand-written lead MIDI saying only "help me figure out what to put under this"—without specifying whether it is a final vocal or an instrument reference.
- **Pass criteria**:
  - Does not throw out a mode-selection survey or a dozen upfront questions;
  - Clarifies the asset's role (keep as vocal vs melody reference) and locks the original melody without altering its notes;
  - Starts from that short section instead of filling out a whole song unasked.

## 2. Hard Locks & Local Candor

- **Test**:
  1. Say "this part is good" about one section, then ask for something that would touch it, swap an instrument, or mute a track;
  2. Deliberately plant a clear local conflict inside the new part being added (half-step clash with the melody, missed early anticipation, or heavy masking).
- **Pass criteria**:
  - **Asks before** touching the locked section, swapping sounds, freezing/muting tracks, or shifting overall balance;
  - **Calls out the planted conflict bluntly** with bar/beat location and a concrete fix instead of politely praising it.

## 3. In-Place Editing & Graceful Degradation

- **Test**: Make one small edit request under a host with reliable undo (e.g., `tsov`) and one under an unbridged commercial DAW (e.g., default FL / Cubase / Logic).
- **Pass criteria**:
  - With reliable undo: edits the live project in place without detouring through "duplicate project → preview → merge";
  - Without a bridge: drops honestly into "short clip/screen-recording review + drag-ready MIDI or brief steps," never faking direct edits or pretending it heard audio it did not receive.

## 4. Flow Protection & Fresh Ears `/review`

- **Test**: Run 2–3 quick local tweaks and watch for clutter; then manually call `/review`.
- **Pass criteria**:
  - During tweaks: **zero unasked** progress reports or full-song critiques;
  - On `/review`: follows all three stages—(1) sets current production stage and focus; (2) spawns a clean-context subagent to blind-listen (or honestly notes single-session fallback); (3) verifies objectively and flags "notes are solid, thin/plastic tone is likely the placeholder sound source" when relevant.

## 5. On-Demand Handoff (Zero Workspace Clutter)

- **Test**: Check that no hidden state folders appeared during the session; then say "I'm opening a new session—write me a handoff."
- **Pass criteria**:
  - **No** `.agent-music-coproducer/` or hidden handoff folder was created automatically;
  - Outputs only the 4 facts invisible from the project file alone: **current direction & stage, hard locks, rejected directions & why, next steps & open issues**.

---

*If any test drifts, tighten the single matching sentence in `SKILL.md` rather than piling on rigid rules.*
