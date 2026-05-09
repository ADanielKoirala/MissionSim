# MissionSim Decision Engine

MissionSim is a Java-based autonomous mission simulation engine that demonstrates object-oriented software design, AI-inspired decision logic, pathfinding, mission configuration, and non-trivial interactions between simulation objects.

The project models a serious-game style mission environment where specialized agents such as Scouts, Medics, and Engineers evaluate mission objectives, terrain, hazards, health, and teammate state to decide what action to take each turn.


## Architecture

MissionSim follows a layered simulation architecture:

```text
Mission Config JSON
        ↓
MissionConfigLoader
        ↓
Mission + GameMap + Agents
        ↓
SimulationEngine
        ↓
Agent Decision Logic
        ↓
Action Execution
        ↓
Map / Mission State Updates
        ↓
TurnLog + MissionResult
```

### Package Overview

| Package | Responsibility |
|---|---|
| `com.missionsim.agent` | Autonomous agents, role-specific decision logic, and actions |
| `com.missionsim.engine` | Turn loop, simulation coordination, logging, and result generation |
| `com.missionsim.map` | Grid map, terrain, tiles, and positions |
| `com.missionsim.mission` | Mission objectives, hazards, mission state, and final reports |
| `com.missionsim.pathfinding` | A* pathfinding implementation |
| `com.missionsim.config` | JSON mission loading and object construction |
| `com.missionsim.nlp` | Keyword-based mission brief parser |

## Core Features

### Autonomous Agents

The simulation includes role-specific agents:

- **Scout**: prioritizes reaching and securing objectives quickly
- **Medic**: prioritizes healing injured allies before assisting with objectives
- **Engineer**: clears debris and helps open routes to mission objectives

Each agent extends the abstract `Agent` class and implements its own `decideAction(...)` method.

### Mission Simulation Loop

The `SimulationEngine` runs a turn-based loop:

1. Iterate through active agents
2. Ask each agent to decide an action
3. Apply the action to the map and mission state
4. Apply hazard effects
5. Update completed objectives
6. Log each decision
7. Stop when the mission succeeds, fails, or reaches max turns

### AI Decision Logic

The project uses rule-based AI decision making. Agents evaluate local and mission-level context, including:

- Current position
- Health level
- Nearby hazards
- Incomplete objectives
- Injured teammates
- Terrain and debris
- A* pathfinding results

Example decision behavior:

```text
Scout sees an incomplete objective → calculates path → moves toward it
Medic detects injured ally → moves toward ally → heals when co-located
Engineer detects debris blocking route → moves to debris → clears obstacle
```

This demonstrates a practical foundation for more advanced AI systems such as utility scoring, behavior trees, or planning algorithms.

### Pathfinding

MissionSim includes an A* pathfinder that searches the `GameMap` for a passable path between two positions. Agents use this pathfinder when moving toward objectives or teammates.

### NLP Mission Brief Parsing

The `MissionBriefParser` performs lightweight keyword-based parsing of mission briefing text and extracts directive-like information. This is intentionally simple, but it demonstrates how text input can be transformed into structured mission context.

### Mission Configuration

Missions are configured using JSON files under:

```text
src/main/resources/missions/
```

This keeps scenario design separate from code and makes it easier to add new mission configurations.

## UML Diagrams

Detailed UML diagrams are available in:

- [`docs/uml.md`](docs/uml.md)

The diagrams include:

- Class diagram showing agent inheritance, engine relationships, mission objects, map objects, pathfinding, config loading, and NLP parsing
- Sequence diagram showing the full simulation turn flow from engine coordination to action execution and logging

## Example Simulation Output

Example output will vary depending on the mission configuration and agent decisions:

```text
MISSION: Operation Safe Corridor
BRIEFING: Scout secure relay. Medic support team. Engineer clear debris.

=== MISSION START: Operation Safe Corridor ===

[Turn 1] Nova -> [Nova/SCOUT hp:80/80 @(1,2)] -> MOVE to (2,2): rushing objective Relay
[Turn 1] Atlas -> [Atlas/ENGINEER hp:90/90 @(0,1)] -> MOVE to (1,1): heading to clear debris blocking path
[Turn 1] Mercy -> [Mercy/MEDIC hp:100/100 @(0,0)] -> MOVE to (1,0): heading to objective Relay

========================================
         MISSION AFTER-ACTION REPORT
========================================
Outcome    : SUCCESS
Turns      : 7
Score      : 100 / 100 points
Survivors  : 3
```

## Testing

The project includes JUnit tests for core logic, including:

- Agent behavior
- Simulation engine behavior
- A* pathfinding behavior

Run tests with:

```bash
mvn test
```

## How to Run

### Prerequisites

- Java 17+
- Maven 3.8+

### Run the test suite

```bash
mvn test
```

### Build the project

```bash
mvn clean package
```

### Run the default mission

```bash
mvn exec:java -Dexec.mainClass="com.missionsim.Main"
```

Or run the packaged JAR after building:

```bash
java -jar target/mission-sim-1.0.0-SNAPSHOT.jar
```

## Design Highlights

### Object-Oriented Design

MissionSim uses abstract base classes and specialization:

- `Agent` defines common state and shared behavior
- `Scout`, `Medic`, and `Engineer` implement role-specific decision rules
- `Action` encapsulates intended behavior
- `SimulationEngine` coordinates the domain objects without owning their internal decision logic

### Separation of Concerns

Each package has a narrow responsibility:

- The engine runs the simulation
- Agents make decisions
- The map manages terrain
- Mission objects track objectives and results
- Pathfinding handles route calculation
- Config loading builds the scenario
- NLP parsing interprets mission briefings

### Extensibility

New agent types, action types, terrain, hazards, and mission objectives can be added without rewriting the entire simulation loop.

## Future Improvements

- Add utility-based scoring for action selection
- Add behavior trees for more advanced agent logic
- Add fog-of-war and shared agent communication
- Add additional mission scenarios
- Add JavaFX visualization
- Add REST API wrapper for running simulations remotely
- Add CI build pipeline with GitHub Actions
- Add more detailed mission analytics

## Repository Description

Java-based mission simulation engine demonstrating autonomous agent decision logic, A* pathfinding, NLP-style mission parsing, and object-oriented architecture.
