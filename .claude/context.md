# Pixietown — AI Context

## Architecture

- Single self-contained HTML file (`pixietown.html`) — canvas + vanilla JS
- No build tooling — keep it simple until we need it
- Pixel-art rendered on `<canvas>` at 3x scale, 16px tile grid (~30x20 tiles)
- Seeded RNG (seed=42) for deterministic tree/forest placement

## Layout — Circular Village

The town uses a circular layout centered on tile (15, 10):

- **Center**: 3x3 animated fountain at tiles (14,9)-(16,11)
- **Buildings**: 6 buildings arranged in a circle at ~radius 8-9 tiles, evenly spaced at 60-degree intervals
- **Ring path**: Circle of path tiles at radius ~5 from center connecting all buildings
- **Radial spokes**: 6 paths from fountain outward to each building's door
- **Forest**: Dense forest (80% fill) for tiles with distance > 11 from center; forest edge (40% fill) for distance 10-11; clearing inside distance < 10

### Building Positions (clockwise from top)

| Angle | Building | Tile (x,y) | Size | Agent |
|-------|----------|------------|------|-------|
| 12 o'clock | Town Hall | (13, 1) | 5x4 | Mayor Claud |
| 2 o'clock | Workshop | (20, 5) | 4x3 | Forge |
| 4 o'clock | Observatory | (20, 13) | 4x3 | Iris |
| 6 o'clock | Tavern | (13, 16) | 5x3 | Lyric |
| 8 o'clock | Post Office | (6, 13) | 4x3 | Hermes |
| 10 o'clock | Library | (6, 5) | 4x3 | Page |

## Design Decisions

- **Circular layout**: The village is a clearing in the woods — fountain at center, buildings in a ring, dense forest beyond. More organic and cozy than the old grid layout.
- **Fountain as center**: Replaces the old pond. Serves as the bell location for dispatch (equidistant to all buildings). Mayor walks to fountain to ring bell.
- **Forest depth effect**: Trees further from center get subtle darkness overlay for depth.
- **Bell on fountain pillar**: Moved from Town Hall roof so dispatch bell rings radiate from village center.
- **Idle wander is circular**: Agents wander in a circle around their home building, not rectangular.
- **Meeting nudge toward center**: Agent meetings nudge slightly toward fountain as natural gathering spot.

## Agent Roster

| ID | Name | Role | Building | Personality |
|----|------|------|----------|-------------|
| mayor | Mayor Claud | Orchestrator | Town Hall | Wise and decisive. Delegates tasks with care. The singular point of contact. |
| archivist | Page | Knowledge / RAG | Library | Quiet and methodical. Remembers everything. Loves organizing information. |
| builder | Forge | Code Generator | Workshop | Energetic and practical. Builds things fast. Occasionally overengineers. |
| courier | Hermes | Messenger / API | Post Office | Swift and chatty. Loves delivering messages. Never forgets a route. |
| scout | Iris | Research / Web | Observatory | Curious and far-seeing. Always scanning the horizon for new information. |
| bard | Lyric | Creative / UX | Tavern | Artistic and expressive. Turns raw data into beautiful stories. |

## Research Notes

### Gastown (Steve Yegge)
- Multi-agent orchestration framework in Go (~189k LOC)
- Manages 20-30 parallel Claude Code agents
- Agent roles: Mayor (orchestrate), Polecats (parallel execute), Witness & Deacon (monitor), Refinery (merge)
- Work units = "beads", isolation via git worktrees
- Key insight: shift from "dev + 1 AI" to "dev as factory operator managing agent swarms"
- Sources: github.com/steveyegge/gastown, steve-yegge.medium.com

### OpenClaw / Mission Control (Bhanu Teja P)
- Repo: github.com/crshdn/mission-control
- 10 AI agents working as a team on top of OpenClaw
- OpenClaw = persistent AI agent daemon: real-world tool access, persistent sessions, message routing
- Mission Control dashboard: agent management + kanban task board
- Each agent has personality files: SOUL.md, USER.md, AGENTS.md — maps to our "agent soul" concept
- Quality control: master agent ("Charlie") approves tasks — maps to our Mayor

### Mapping to Pixietown
- SOUL.md per agent = our agent soul/personality (already implemented)
- Kanban flow = our goal system phases
- Master agent Charlie = our Mayor Claud
- Persistent Gateway daemon = the town itself, always alive
- Task auto-dispatch = Mayor's dispatch moment (bell ring)
- **Future**: Pixietown could be a pixel-art frontend for an OpenClaw Gateway

## Version History

- **v0.1**: Initial prototype — grid layout, 6 agents, goal system, idle behavior, speech bubbles, particles, day/night
- **v0.2**: Mayor's dispatch moment (bell ring), collaboration paths, status indicators above buildings, generative pixel-art portraits
- **v0.3 (current)**: Circular village layout with central fountain, dense forest surround, ring+spoke path system
