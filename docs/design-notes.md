# Design Notes & Decision History (v0.1)

This document records the design conversations and trade-offs that shaped `agent-music-coproducer` from an early heavy draft into a 42-line open-source Skill—so contributors understand *why* it stays thin instead of growing rigid checklists.

> Note: Fully sanitized (no private paths, personal identifiers, unreleased song titles, or copyrighted textbook excerpts). Intentionally omitted from `SKILL.md`'s routine routing to save context tokens.

---

## 1. Background & Starting Consensus

This Skill grew out of multi-turn human-AI music production sessions (across tracked songs, roughly 71.5% of creative/revision turns were not generating new notes, but listening, disliking, adjusting, cutting, and rolling back). The goal was never a one-click black-box generator, but a thin shared instinct so anyone—theory-trained or not—can steer a real DAW song by ear.

Four baseline UX agreements anchored the design from day one:

1. **Co-producer by default**: Adapt naturally to the user's phrasing—no mode menus or memorized command words.
2. **Protect creative flow**: Stay tight to the active edit; skip unasked progress recaps or global critiques.
3. **Human-triggered reviews**: Global listening waits for natural requests or `/review`.
4. **Defer cross-host user profiles**: Avoid inventing complex cross-Agent preference storage upfront.

---

## 2. Core Pivot: From a 4-Tier Permission Matrix to Thin 4 Boundaries

Early drafts split actions into A/B/C/D permission tiers (silent / preview / ask-first / hard-stop) with fixed step sizes, retry caps, and deletion rules.

Reviewing real sessions triggered a sharp pivot: **delete the bloated matrix.**

- **Core judgment**: Modern frontier Agents calibrate step size and style naturally over a few turns. Heavy rules box creativity in, turning a co-producer into a timid intern raising their hand on every bar.
- **Correcting two literal misreads of past logs**:
  1. Early "reject full-section draft and go track by track" moments were boundary tests of model capability—not a permanent ban on multi-track drafts.
  2. Defaulting to **in-place edits on the live project** fixed an annoying Agent habit of detouring through "isolated preview copy → render → merge back," which burned tokens, ignored built-in undo/rollback, and contradicted how musicians actually work inside a DAW.
- **Final thin 4 boundaries**:
  1. Edit in place when host undo is reliable (copy/branch only when undo is absent or parallel variants are requested).
  2. Source material, lead melodies, and verbally approved sections are **hard locks**; ask before touching locks, swapping sounds, freezing/muting, or shifting overall balance.
  3. Keep the right to push back bluntly on **local hard conflicts**, while saving global critique for `/review`.
  4. Leave step size, retries, cuts, and reply length to organic multi-turn alignment. *(External spend, installs, licensing, privacy uploads, and final sign-off remain human calls.)*

---

## 3. Foundational Axiom: Music Creation ≠ Software Development

> **Music creation is not software development. Code requirements can be vague, yet code must be exact to run; music lives on randomness and compromise—a line that sounds plain alone can transform the full mix.**

This single sentence resolves two seemingly opposite rules cleanly:

- **Protect unfinished drafts**: Do not audit sketches with compiler rigor or interrupt flow with global commentary.
- **Counteract AI sycophancy locally**: Real testing showed models agree politely even when detecting real clashes unless explicitly told to speak up. Hence: **bluntly flag hard conflicts tied directly to the current step**—and stay quiet about the rest.

---

## 4. Dropping Hidden State Directories

Early plans proposed a `.tsov/`-style handoff directory tracking song state across sessions. Evaluating real users killed that idea:

- Power users already keep their own cross-session workflows;
- Everyday musicians and beginners mostly stay on one Agent subscription whose built-in compaction and memory search already cover typical needs;
- Maintaining extra hidden state risks stale summaries misleading new sessions after manual DAW tweaks.

**Decision**: Zero background files or hidden folders. Only when the user asks to write a handoff, extract the **4 facts invisible from the project file alone**: current direction & stage, hard locks, rejected directions & reasons, and next steps/open issues.

---

## 5. Beginner Scaffolds, Reference-First & Copyright Discipline

1. **Separate score vs sound source inside `/review`**: Beginners hearing "thin / fake / plastic" often panic and rewrite good chords. Reviews explicitly check notes first and call out placeholder instruments or trigger glitches when writing is actually solid.
2. **Reference-First primary, 7 zero-jargon style cards fallback**: One familiar song beats a textbook chapter. The lightweight style map exists only for cold starts and includes when core sounds need early locking per genre.
3. **Strict open-source hygiene**:
   - Zero excerpts from copyrighted textbooks or dense jargon tables (external personal libraries can always be mounted separately by the user).
   - Zero hardcoded plugin/freebie shopping lists—those age quickly; search fresh only when a sound swap is truly needed.

---

## 6. Fresh Ears 3-Stage `/review` Architecture

Borrowed from studio mixing practice, `/review` separates listening from verification to eliminate sunk-cost bias:

1. **Main session sets stage & focus** (never applying mastering critique to a rough sketch);
2. **Clean-context subagent blind-listens** (zero edit log baggage—evaluates overall feel, current section, and transitions; degrades transparently when subagents are unavailable);
3. **Main session verifies objectively** (mutes, missing tracks, levels, True Peak, and score-vs-sound-source attribution).

Output length has **no hard limit**—let project complexity and conversational rapport guide depth.

---

## 7. Cross-DAW Reality & Trimming Down to v0.1

Checking mainstream DAWs paired with native-audio frontier models as of late 2026 made the real bottleneck obvious: **models gained ears; commercial DAWs still have an Audio Feedback Gap**:

- **Audio feedback & headless render gap**: Most commercial DAW bridges cannot stream live audio back or offer universal headless offline section rendering, preventing automated "edit → render → blind-listen" loops.
- **Atomic undo gap**: `tsov` (and REAPER using explicit `Undo_BeginBlock` / `Undo_EndBlock`) handle in-place rollback cleanly; Ableton Live relies on Max for Live without a universal headless render API; FL Studio splits scripting APIs without script-level atomic undo; Cubase and Logic Pro remain even more constrained.

Hence the pragmatic split: **full closed loop** on `tsov` / bridged REAPER, and **audio co-creation** (10–30s clips/screen recordings + drag-ready MIDI) on default commercial DAWs.

Trimming the early heavy design (10-stage textbooks, state machines, schemas/scripts, large knowledge packs) down to **pure Markdown, zero scripts, and a 42-line `SKILL.md`** kept the whole core readable, hackable, and durable across Agents.
