English | [简体中文](README.zh-CN.md)

# agent-music-coproducer

A **cross-Agent, cross-DAW co-production Skill** for music creators and non-musicians alike.

It is not a one-click "prompt-to-song" slot machine, nor a bloated software-engineering pipeline bolted onto songwriting. It is a thin set of shared instincts that lets humans and AI Agents collaborate directly inside real DAW projects—protecting creative flow, giving honest ears when asked, and staying out of the way the rest of the time.

## Core Design Principles

1. **Co-producer by default**: Adapts depth naturally to how you speak. Specific instructions get focused execution; vague ideas or questions open up a collaborative conversation. No mode-selection questionnaires, no magic commands to memorize.
2. **Music creation ≠ software engineering**: Code breaks if one semicolon is wrong; music lives on randomness and compromise. A phrase that sounds plain solo can make the whole band click. Never grade a rough draft with a compiler's mindset.
3. **Thin boundaries, calibrated in dialogue**: Keep only the high-cost guardrails (locked sections, audible change confirmations, external risks, final sign-off) and counteract default LLM habits (blind praise, copying projects instead of using undo). Step size, retry count, cuts, and response length evolve organically over turns.
4. **Fresh Ears `/review`**: Stays quiet on big-picture critique during active work. When you explicitly call `/review`, the main session sets the production stage, spawns a clean-context subagent to blind-listen for subjective impressions, and then verifies objectively against the project.

## Repository Structure (Loaded on Demand)

```text
agent-music-coproducer/
├── LICENSE                       # Standard MIT License
├── README.md                     # English homepage (this file)
├── README.zh-CN.md               # Chinese overview
├── SKILL.md                      # Ultra-thin entry point (42 lines) + routing
├── core/
│   ├── collaboration.md          # Flow protection, local candor, 4-item handoff
│   └── environment.md            # Capability probing & graceful degradation
├── workflows/
│   ├── kickoff.md                # Low-friction start from hums, seeds, or drafts
│   ├── review.md                 # 3-stage Fresh Ears /review workflow
│   ├── sound-and-mixing.md       # Vague-feedback triage & sound-source timing
│   ├── style-and-reference.md    # Reference-First + 7 zero-jargon style cards
│   └── delivery.md               # Pre-export technical floor & editable backups
├── adapters/
│   ├── generic-daw.md            # Audio co-creation for FL/Cubase/Logic/Ableton
│   ├── reaper.md                 # REAPER ReaScript/MCP closed-loop notes
│   └── tsov.md                   # tsov native command-layer/MCP closed-loop
├── docs/
│   ├── design-notes.md           # Sanitized design discussion & rationale
│   └── smoke-test.md             # Zero-cost verification checklist
└── examples/
    └── cases-sanitized.md        # 4 real-world troubleshooting cases (sanitized)
```

## Install & Use

Pure Markdown, zero scripts, zero dependencies—compatible with the Agent Skills convention. Drop the `agent-music-coproducer/` folder into your Agent's skills directory (or reference `SKILL.md` directly in chat):

- **Codex**: `.agents/skills/agent-music-coproducer/` (or user-level skills directory)
- **Antigravity**: `.agents/skills/agent-music-coproducer/` (or local global skills directory)
- **Claude Code**: `.claude/skills/agent-music-coproducer/`
- **OpenCode**: `.opencode/skills/agent-music-coproducer/`

> All mainstream Agents read these English skill instructions seamlessly and reply in whatever language you write in (English, Chinese, Japanese, etc.).

### Natural Opening Examples

- **Start from a seed**: `I hummed a chorus melody as a piano reference—help me sketch a groove under it.`
- **Focused tweak**: `The drums feel slightly rushed here. Loosen them a touch, and don't touch the lead melody.` *(Stays focused; no unasked global review.)*
- **On-demand review**: `/review` *(Main session sets stage → clean-context subagent blind-listens → main session verifies objectively & separates score vs sound-source issues.)*
- **On-demand handoff**: `I'm opening a new session—write me a short handoff.` *(Never creates hidden handoff folders; outputs only 4 key facts when asked.)*

After installing, run [docs/smoke-test.md](docs/smoke-test.md) on a throwaway 8–16 bar sketch to confirm every core instinct fires properly.

## Cross-DAW Approach

- **In `tsov` (or REAPER with a working script/MCP bridge)**: **Full closed loop**—edit in place, rely on native undo/rollback, render sections/stems, check levels, and run Fresh Ears `/review`.
- **In FL Studio / Cubase / Logic Pro / Ableton Live**: **Audio co-creation mode**—no fragile UI injection bridges. Export a 10–30s WAV clip (or audio screen recording) for listening review, and receive drag-ready MIDI parts or brief manual steps.

> Note: Contains no private project audio, copyrighted textbook excerpts, or vendor promotion lists.

## License

Standard [MIT License](LICENSE)—compatible with every Agent and tool ecosystem, with zero vendor or model exclusions.
