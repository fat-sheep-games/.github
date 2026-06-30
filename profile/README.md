# Fat Sheep Games

Welcome to the **Fat Sheep Games** GitHub organization.

This organization currently hosts the repositories for **Isekai Simulator**, an experimental online RPG / MMORPG prototype focused on server-authoritative simulation, voxel-based worlds, action combat, AI-driven entities, and a Godot client.

The project is split into multiple repositories so each part of the architecture can stay focused and evolve independently.

## Isekai Simulator repositories

### [isekai-simulator-client](https://github.com/fat-sheep-games/isekai-simulator-client)

The **client** repository contains the Godot-based game client.

Its main goal is to present the world to the player, handle visuals, animations, input, UI, networking with the game server, and local rendering of replicated world state.

This repo is responsible for things like:

* Godot scenes and scripts
* Player camera and controls
* Entity visuals and animations
* Health bars, combat feedback, and UI
* Rendering chunks, world objects, and replicated entities
* Client-side networking bridge

The client should not own important gameplay decisions. The server/world simulation remains authoritative.

---

### [isekai-simulator-server](https://github.com/fat-sheep-games/isekai-simulator-server)

The **server** repository contains the runtime game server.

Its main goal is to host the online game session, receive player inputs, run the authoritative world simulation, and replicate state back to connected clients.

This repo is responsible for things like:

* Client connections
* Login/session flow
* Game runtime loop
* Network packet routing
* Replication systems
* Content handshake
* Metrics and logging
* Integration between the world simulation and connected players

The server coordinates the simulation, but most gameplay rules live in the world/domain crates.

---

### [isekai-simulator-world](https://github.com/fat-sheep-games/isekai-simulator-world)

The **world** repository contains the core gameplay simulation.

Its main goal is to own the authoritative game state and implement the rules that make the world behave.

This repo is responsible for things like:

* Entity state
* Combat systems
* Ability resolution
* AI decision-making
* Movement goals
* Physics integration at the world level
* Voxel/world mutation logic
* Runtime world objects
* Timers and simulation systems

This is where most of the actual “game logic” lives. The server runs it, and the client visualizes the results.

---

### [isekai-simulator-protocol](https://github.com/fat-sheep-games/isekai-simulator-protocol)

The **protocol** repository defines the network messages shared between the client and server.

Its main goal is to keep communication types centralized and consistent across the project.

This repo is responsible for things like:

* Client-to-server messages
* Server-to-client messages
* Replication packets
* Ability input packets
* World/content handshake messages
* Shared serialization types

Both the client and server depend on this repo so they agree on how to talk to each other.

---

### [isekai-simulator-content](https://github.com/fat-sheep-games/isekai-simulator-content)

The **content** repository contains shared game content definitions and loading logic.

Its main goal is to define data-driven game content separately from the simulation code.

This repo is responsible for things like:

* Ability definitions
* Entity/content configuration
* Map configuration
* World object definitions
* Content manifests
* Data loading and validation

This repo helps keep gameplay data editable without hardcoding every detail directly into the world simulation.

---

### [isekai-simulator-model](https://github.com/fat-sheep-games/isekai-simulator-model)

The **model** repository contains shared domain types used across the project.

Its main goal is to define common data structures that multiple repositories can use without depending on heavier gameplay or runtime code.

This repo is responsible for things like:

* Entity identifiers
* Chunk positions
* Voxel map structures
* Shared math/domain types
* Common game enums and structs
* Lightweight model-layer definitions

This repo should stay relatively clean and dependency-light because many other repositories build on top of it.

---

### [isekai-simulator-physics](https://github.com/fat-sheep-games/isekai-simulator-physics)

The **physics** repository contains lower-level physics and collision logic.

Its main goal is to provide reusable physics behavior for the world simulation.

This repo is responsible for things like:

* Kinematic movement
* Collision detection
* Movement resolution
* Grounding and stepping behavior
* Sweep/collision helpers
* Static world collision support

The world simulation uses this repo to move entities and resolve interactions with the voxel world and static colliders.

---

## Repository relationship overview

A simplified view of the architecture:

```text
Godot Client
    |
    | uses
    v
Protocol <-----------------------------+
    |                                  |
    v                                  |
Game Server ---------------------> World Simulation
                                       |
                                       +--> Content
                                       |
                                       +--> Model
                                       |
                                       +--> Physics
```

In practice:

* The **client** renders the game and sends player intent.
* The **server** owns connections and runs the game loop.
* The **world** owns authoritative gameplay rules.
* The **protocol** defines shared network messages.
* The **content** defines data-driven game configuration.
* The **model** defines shared domain structures.
* The **physics** handles reusable movement and collision behavior.

## Project direction

Isekai Simulator is currently an experimental online RPG prototype exploring:

* Server-authoritative multiplayer simulation
* Chunked voxel worlds
* Action combat
* AI-controlled monsters
* Replicated world state
* Godot client rendering
* Data-driven abilities and content
* MMORPG-inspired gameplay systems

The project is still evolving quickly, so some repository responsibilities may change over time as the architecture becomes cleaner.

## Notes for contributors

This project favors:

* Small, focused changes
* Clear ownership between repositories
* Server-authoritative gameplay
* Data-driven content where practical
* Keeping simulation logic out of the client
* Keeping networking/replication separate from gameplay rules

When in doubt, prefer placing logic in the repository that naturally owns the concept:

* Visuals and input: `client`
* Network/session runtime: `server`
* Gameplay rules: `world`
* Shared packets: `protocol`
* Shared definitions: `model`
* Content data: `content`
* Movement/collision primitives: `physics`
