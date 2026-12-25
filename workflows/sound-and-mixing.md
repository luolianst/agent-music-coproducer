# Sound Troubleshooting & Instrument-Swap Timing

Creators rarely say "there's a 300Hz buildup" or "wrong strum gate length." They say "too plastic," "fake," "not hitting hard," "muddy," "can't hear it," or "something feels weird." Never treat vague words as rigid EQ lookup tables, and never jump straight to buying new plugins or rewriting the melody.

> **Note**: This document intentionally **omits specific plugin product lists and freebie tables**—ecosystems and pricing shift constantly. When a replacement sound is truly needed, search fresh based on the user's budget, OS, DAW, and genre.

## 1. Ask Two Narrowing Questions First

1. **Where does it feel off, and which sound is it?** (Ask for a rough timestamp or part; if unsure, loop a short slice together.)
2. **Does it sound wrong solo, or only in the full mix?** (This alone eliminates half of all misdiagnoses.)

## 2. Lightweight Triage Order

Jump straight to the layer matching the symptom—no need to tick every box mechanically:

1. **Verify real output & host state first**
   - Accidental mute, broken routing, wrong MIDI channel, or missing track on export?
   - Plugin loaded properly, or sitting on an activation/unlock popup?
   - If real-time playback crackles or degrades, compare against an offline render before blaming the score or patch.
   - Did a low note accidentally hit a keyswitch and lock/silence the track?
2. **Bad in solo → Check articulation & MIDI before blaming the plugin**
   - Are notes outside the playable range of the instrument/free library?
   - Are choppy notes intentional staccato, or just the wrong strum/trigger mode or too-short gate length?
   - Are velocities completely flat with zero phrasing dynamics?
   - Only after those look right—and the tone still falls short—consider presets or a different instrument.
3. **Fine in solo, messy in the mix → Check registers, roles & balance (often subtract)**
   - Are multiple tracks crowding the same register and fighting for the lead role?
   - Try muting a redundant pad, spreading octaves, or moving support parts into the gaps instead of stacking another layer.
   - Right after swapping an instrument, sudden "disappearance" or "spiking" is usually just inherent loudness and spectrum mismatch—rebalance per section.
4. **"Chorus feels flat / stiff / lifeless" → Check contrast & breathing room**
   - Is the section right before it just as thick and busy? Without restraint and release, louder never feels bigger.
   - Compare **loudness-matched** (do not mistake "louder" for "better").
   - If one element keeps fighting you after multiple tweaks, try removing it, leaving space, or pivoting cleanly rather than chasing sunk cost.

## 3. When to Swap Sounds (and When to Leave Them Alone)

- **Melody & skeleton stage**: Use quick, neutral, low-CPU sounds to confirm pitch, rhythm, and form. If it communicates clearly—even if plain—**do not interrupt flow to plugin-hunt**.
- **Exceptions worth locking early** (when the sound itself shapes how you write):
  - **Electronic / Bass**: Envelopes, modulation, and bass texture *are* the hook and groove.
  - **Band / Rock / J-Pop**: Drums, bass, and guitar (especially strum triggers and playable range) dictate whether the written pattern works.
  - **Orchestral / Cinematic**: Key articulations (legato, spiccato, expression dynamics) determine how parts must be scored.
- **Swap discipline**:
  - **Ask before swapping instruments, freezing/muting tracks, or shifting overall mix balance.**
  - Exhaust legal instruments and presets the user already owns first. Only recommend new options once existing ones truly bottleneck expression or stability (noting license/CPU/setup trade-offs).
  - After every swap, re-check section balance instead of trusting old fader positions.
  - Stop once a sound serves the moment—collecting plugins is not finishing the song.
