# Maker-and-Made

![status](https://img.shields.io/badge/status-ACTIVE-brightgreen)
![license](https://img.shields.io/badge/license-MIT-blue)

![MaAM Battlefield Negotiation — Season Banner](assets/images/battlefield-negotiation-v003.png "MaAM Battlefield Negotiation")

---

## MaAM: Maker-and-Made

**Maker-and-Made** is an experimental AI/IP project about entities made by other entities.

The project began with a simple question:

> How does a created being resemble, resist, or transform the intention of its maker?

It is now growing into **MaAM**, an original IP and research sandbox where bots, character engines, support agents, and simulation tools are designed together.

MaAM is not only a chatbot collection. It is a world model for:

- makers and made entities
- character AI experiments
- stateful bots
- personality simulation
- support agents with explicit safety boundaries
- game/Unity visualization prototypes

### Skyride (10m-preview) | Test Video

![Baek Gijun and Onion Bot riding a roller coaster at sunset](artifacts/skyride/Skyride_Glow_BKG-O_ONN-O.gif)

Baek Gijun (BKG-O) waves on the way down. Onion Bot (ONN-O) keeps both hands near the bar and saves a small smile for the end.

---

## Current Direction

The project is currently focused on turning each entity into a testable bot or engine.

The most active line is **OnionTest**, now organized as a project team:

```text
OnionTest / health-team
├─ ONN-C  Five Flavor Onion character engine
├─ MND-N  bounded support and safety agent
├─ TRN-N  movement support (joining)
├─ NTR-N  nutrition support (planned)
└─ CUR-N  historical research perspective (planned)
```

The goal is to make a playable simulation first, then refine the detailed psychology, personality, motion, and visual systems.

---

## Project Team Structure

```text
Maker-and-Made / MaAM
└─ Projects
    └─ oniontest
        └─ teams
            └─ health-team
                ├─ ONN-C
                ├─ MND-N
                ├─ TRN-N
                ├─ NTR-N
                └─ CUR-N
```

---

## Active Components

### ONN-C — Onion Character Engine

ONN-C is the current playable entity prototype.

It uses the **Five Flavor Onion** model as a character personality and state engine.

Current implementation:

- Big Five / OCEAN keyword scoring
- emotion scoring
- interaction memory
- playable state estimation
- `bright`, `mixed`, `guarded`, `dark`, `recovering`, `safety` stages
- CLI play loop
- optional NVIDIA-compatible expression layer

Location:

```text
src/projects/oniontest/teams/health-team/onn-c/
```

Run:

```bash
python src/projects/oniontest/teams/health-team/onn-c/play_cli.py
```

Optional NVIDIA expression mode:

```bash
python src/projects/oniontest/teams/health-team/onn-c/play_cli.py --nvidia
```

The model is expression-only. ONN-C state and safety decisions remain rule-based and inspectable.

---

### MND-N — Bounded Support Agent

MND-N is not a therapist or diagnostic system.

It is a bounded support agent that reads ONN-C state and player context, then provides safety-aware support recommendations.

Current support layers:

- Safety Gate
- Context Monitoring Layer
- Keyes Green / Yellow / Red signal layer
- PERMA / Flourish support recommendation
- NVIDIA-compatible expression layer fallback
- optional bilingual psychology LightRAG retrieval

Location:

```text
src/projects/oniontest/teams/health-team/mnd-n/support_layers/
```

The psychology knowledge pipeline, its local-data policy, and the future
SFT/LoRA/preference-training notes are kept in:

- [`MND-N knowledge README`](src/projects/oniontest/teams/health-team/mnd-n/knowledge/README.md)
- [`MND-N training roadmap`](src/projects/oniontest/teams/health-team/mnd-n/knowledge/TRAINING_ROADMAP.md)

Core rule:

```text
LLM expression may speak.
State, safety, and policy decisions remain in explicit engines.
```

---

### OnionTest Lab

`docs/research` is the Korean experiment log and design lab for ONN-C × MND-N.

It contains:

- architecture notes
- reference lab
- flourishing / PERMA notes
- Unity auto-labeling notes
- research diary files

Location:

```text
docs/research/
```

---

## Safety and Design Principles

This project avoids clinical claims.

The support systems are designed as non-medical, game/simulation support tools.

Principles:

1. Do not diagnose the player.
2. Do not assign pathological labels to the player or character.
3. Treat Dark Onion as a simulation state, not a disorder.
4. Pause gamified guidance when safety signals appear.
5. Keep state, memory, safety, and policy decisions inspectable.
6. Use LLMs as expression helpers, not hidden decision engines.

---

## Project Layout

```text
src/projects/
├─ oniontest/
├─ manmijournel/
└─ maam-kitchen-contest/

characters/
├─ <character-id>/
└─ archived/

docs/research/
├─ journal/
├─ ideas/
└─ experiments/

assets/images/
artifacts/examples/
tools/prompts/
tests/
```

---

## Quick Start

Run the playable OnionTest CLI:

```bash
python src/projects/oniontest/teams/health-team/onn-c/play_cli.py
```

Commands inside the CLI:

```text
/help   show commands
/state  show memory summary
/reset  clear CLI play memory
/quit   exit
```

Optional NVIDIA expression mode:

```bash
# PowerShell
$env:NVIDIA_API_KEY="YOUR_KEY"
$env:NVIDIA_MODEL="nvidia/nvidia-nemotron-nano-9b-v2"
python src/projects/oniontest/teams/health-team/onn-c/play_cli.py --nvidia
```

If the NVIDIA key or endpoint is unavailable, the CLI falls back to deterministic template dialogue.

---

## Roadmap

Near-term:

- refine ONN-C state transitions
- tune Dark Onion / recovery behavior
- improve multilingual input handling
- connect NVIDIA/Nemotron expression mode
- map ONN-C states to Unity motions
- label 97 onion GLB motions

Mid-term:

- Unity visualization room
- ONN-C motion controller
- MND-N helper UI
- state-to-motion mapping
- richer MaAM character registry

Long-term:

- MaAM as an original character AI / simulation IP
- multiple made entities with distinct engines
- playable research demos
- safe agent orchestration across entities

---

## Documentation

| Area | Path |
|---|---|
| OnionTest lab | [docs/research](./docs/research) |
| OnionTest health team | [src/projects/oniontest/teams/health-team](./src/projects/oniontest/teams/health-team) |
| ONN-C engine | [health-team/onn-c](./src/projects/oniontest/teams/health-team/onn-c) |
| MND-N support layers | [health-team/mnd-n/support_layers](./src/projects/oniontest/teams/health-team/mnd-n/support_layers) |
| Character registry | [characters](./characters) |
| Korean README | [README_KO.md](./README_KO.md) |

---

## License

MIT License

---

## Author

FerryLa
