# Pixietown

A cozy pixel-art multi-agent orchestrator where each agent is a villager with personality, and the town is a living metaphor for agent collaboration.

## How to Run

Open `pixietown.html` in a browser. No build tools required.

## Current State (v0.2)

- Canvas-based pixel-art town with circular village layout, central fountain, surrounding forest
- 6 agent villagers: Mayor Claud, Page (RAG), Forge (code), Hermes (API), Iris (research), Lyric (creative)
- Goal system — Mayor delegates, agents move/work/report back
- Mayor's Dispatch Moment — bell rings from fountain when goal assigned, all agents face center
- Collaboration paths — dotted lines between buildings during active goals
- Status indicators above buildings (Zzz/gears/checkmark)
- Idle behavior — wandering, inter-agent chatter, personality
- Speech bubbles, particle effects, day/night cycle
- Generative pixel-art portraits for each agent
- Sidebar with agent cards + town log
- Click interactions

## Ideas / Next Up

- **Town Hall notice board** — visual work queue showing active goals as posted notices with agent assignments and colored status pins
- **Agent collection system** — unlock/recruit new agents over time; each has a unique generative portrait, personality, and specialty
- **Artifact visualization** — files/data shown as physical objects agents carry between buildings (scrolls, packages, glowing orbs)
- **Relationship graph** — visual connections between agents who interact frequently
- **Building interiors** — click a building to zoom into an interior scene showing the agent at work
- **Real orchestrator hookup** — wire OpenClaw or similar multi-agent framework behind the villagers
- **Arcade building** — add an Arcade representing the clawgames project; pixel-art claw machine inside
- Sound design — chiptune ambient + interaction sfx
- Notification toasts for completed goals
- Agent mood system — happiness/stress affects idle behavior
- Seasonal/weather changes
- Save/load town state to localStorage
- Mobile-friendly layout
- Agent memory — each villager remembers past goals and references them in idle chatter
- Town expansion — new buildings unlock as you add agents
