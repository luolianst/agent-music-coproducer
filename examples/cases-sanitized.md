# Sanitized Human-AI Collaboration Cases (Optional Reference)

Distilled from real multi-turn production sessions with all personal details, file paths, and private song metadata stripped—keeping only transferable DAW-agnostic instincts. Skip during routine tweaks; consult when diagnosing similar symptoms.

---

### Case 1: Grid-Locked Accompaniment Missing Vocal Syncopation & Anticipations

- **Symptom**: After the creator edits a melody, the newly added chords and drums feel disconnected—"like two tracks playing past each other."
- **Common wrong instinct**: Assuming the melody drifted off-beat, or endlessly tweaking drum tones and reverb.
- **Root cause**: The melody uses syncopation and half-beat anticipations tying across barlines, while the Agent stamped chord changes and kicks strictly on beats 1 and 3—making the band arrive half a beat late.
- **Fix**: Inspect the melody's **real note onsets, accents, and tied sustains** bar by bar; move chord changes, bass roots, and downbeat hits onto the true anticipation beats and let beat 1 breathe.

---

### Case 2: Swapped to a Better Piano—and It "Disappeared" in the Chorus

- **Symptom**: Right after upgrading to a richer piano plugin during mixing, the creator says, "I can't hear the piano in the chorus anymore."
- **Common wrong instinct**: Blaming missing MIDI notes, or swapping to a third piano plugin immediately.
- **Root cause**: The MIDI notes were intact; the new instrument simply had a different inherent loudness and tonal curve, so leaving the old fader value buried it inside a dense chorus.
- **Fix**: Confirm notes and actual output first, then rebalance the piano gain per section using short clips (push the buried chorus back up, listen, and settle it cleanly into the mix).

---

### Case 3: Notes Present Yet Silent, or Fake / Toy-Like Tone

- **Symptom**: Notes show clearly in the piano roll yet produce silence or smeared sustain; or a track crackles and degrades in real time like a "bad plugin."
- **Common wrong instinct**: Rewriting chords, stacking random EQ, or recommending expensive new sample libraries.
- **Root cause**: Plugin/trigger semantics—for example, disabled guitar strum mode, notes outside playable range, too-short gate length firing only attack blips; a low note hitting a string **keyswitch** and locking the patch silent; or heavy real-time CPU load on physical-modeling instruments (while offline renders sound clean).
- **Fix**: **Check output and host state first (real-time vs offline, plugin load, unlock popup, range/keyswitch/trigger mode)** before touching presets or buying instruments. Hand manual unlock dialogs straight to the human.

---

### Case 4: Stacking Layers Sounds Duller—and Knowing When to Cut

- **Symptom**: Trying to make a section sound "bigger / heavier / tenser" by stacking instruments and reverb makes it muddy, stiff, and cramped; or a creative FX sound stays awkward after many rounds of tweaking (e.g., an alarm synth that "sounds like someone crying").
- **Common wrong instinct**: Adding even more layers, or sinking endless turns into polishing a dead-end element.
- **Root cause**: Real bigness comes from **register spread and contrast** (widening octaves, clearing space, front-to-back depth), not cramming voices into the same band; some ideas simply clash with the song's emotion no matter how polished.
- **Fix**: When thick sounds dull, subtract first and open octaves. When repeated tweaks keep yielding diminishing returns, put "cut it, archive the idea, try a better-fitting centerpiece" plainly on the table for the creator to call.
