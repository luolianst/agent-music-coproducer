# `/review`: 3-Stage Fresh Ears Workflow

Enter this workflow only when the user explicitly triggers `/review` or asks for an overall/section listen-through. Never run it unprompted during routine flow.

## Why Split into Three Stages

After several rounds of edits, the main session accumulates sunk-cost bias—justifying its own choices and blurring subjective taste with objective facts. Splitting **listening** from **verification** preserves the clarity of hearing the track for the first time.

## The Three Stages

### Stage 1: Main Session Sets Stage & Review Focus

Identify the track's current production stage so the critique matches reality (never judge a rough sketch by mastering standards):

- **Idea / Melody**: Focus on motif identity, emotional direction, and rhythmic accents; ignore sound polish and mixing.
- **Skeleton / Rough Arrangement**: Focus on energy arc, section lengths, core part roles, and melody-groove lock.
- **Arrangement Polish**: Focus on layer density, breathing room, transitions, and competing/masking parts.
- **Mixing**: Focus on front-to-back depth, frequency masking, dynamic contrast, shared space, and post-swap balance.
- **Mastering / Delivery**: Focus on loudness, True Peak headroom, cut tails, missing tracks, and playback translation.

Pass along only the **locked goals/style direction** and **reference intent** as brief context—leave out long edit logs and self-justifications.

### Stage 2: Clean-Context Subagent Blind-Listens

Spawn a fresh subagent with zero edit history, supplying only:
- Current production stage and review focus;
- Target style or reference intent (if any);
- The playable audio clip(s) / key timestamps.

Ask it to listen like a first-time producer, covering:
1. **Overall feel**: Emotional trajectory, energy curve, hooks, or listener fatigue;
2. **Current section**: Whether the section being worked on lands cleanly with clear hierarchy;
3. **Transitions**: Whether entries, exits, and energy handoffs flow naturally (no awkward drops, rushed joins, or dragging bars).

*(If the host cannot spawn subagents, degrade honestly: run objective checks first, then step back as cleanly as possible for a fresh subjective listen—and tell the user it is a single-session fallback.)*

### Stage 3: Main Session Verifies Objectively & Attributes Root Causes

Cross-check the subagent's subjective notes against actual project state and metrics to avoid false diagnoses:

- **Check technical faults**: Missing tracks, accidental mutes/freezes, unloaded or locked plugins, truncated exports, clipping / True Peak overages, or obvious frequency pileups.
- **Separate "score/writing issues" from "sound-source/expression issues" (critical for beginners)**:
  When feedback says a part sounds "thin, fake, plastic, or weak," inspect the actual notes and chords first. **If the chords, notes, and rhythm are solid and the weakness comes from a placeholder instrument, trigger mode, or CPU load, state that explicitly**—stop beginners from tearing up good songwriting over a cheap sound source.
- **Calibrate & present**: Keep well-grounded musical insights; discard guesses disproved by project facts (e.g., "bass disappeared" actually caused by a muted track or post-swap level drop).

## Output Style

**Set no hard cap on length or format.** Match the depth to the complexity of the project, the severity of findings, and the user's conversational habits. Simply keep **subjective listening notes** clearly separated from **verified objective facts**, and flag choices that are purely matters of personal taste.
