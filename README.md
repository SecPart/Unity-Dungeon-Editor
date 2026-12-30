# Unity Dungeon Editor

A node-based editor window for Unity, written in C#. It lets you lay out the rooms of a roguelike dungeon as a graph: create rooms, choose their types, and connect them with corridors.

> **Learning project.** I built this in January 2024 while following a Unity course on roguelike development. The project uses the course's assets (see `Assets/CourseAssets`). I used it to learn Unity Editor scripting and how to model data with ScriptableObjects.

## Features

- Custom editor window with a pannable grid background
- Create and delete room nodes from a right-click menu, move them by dragging
- Draw connections between rooms by dragging with the right mouse button
- Choose a type for each node: small, medium, large, chest or boss room, or corridor (the entrance is added automatically)
- Open a graph by double-clicking its asset
- Graphs are saved as ScriptableObject assets

### Connection rules

The editor rejects connections that would make an invalid dungeon:

- Rooms connect only through corridors, never directly to each other
- Each room has a single parent, and the entrance is always at the top
- A room can have at most 3 child corridors
- Only one boss room can be connected per graph

## Example

`RoomNodeGraph_Level1_1`, one of the 30 room graphs in the project (6 levels, 5 graphs each). Corridors are shown as arrows:

```mermaid
graph TD
    E[Entrance] --> S1[Small Room]
    E --> S2[Small Room]
    S1 --> M1[Medium Room]
    S1 --> S3[Small Room]
    M1 --> S4[Small Room]
    M1 --> C[Chest Room]
    C --> M2[Medium Room]
    M2 --> B[Boss Room]
```

## How to open it

1. Clone the repository and open it with Unity **2021.1.7f1**.
2. Go to **Window > Dungeon Editor > Room Node Graph Editor**.
3. Double-click a graph in `Assets/ScriptableObjectAssets/Dungeon/DungeonRoomNodeGraphs`.

## Code overview

| File | What it does |
|---|---|
| `RoomNodeGraphEditor.cs` | Editor window: drawing, input handling, creating and deleting nodes |
| `RoomNodeSO.cs` | A single room node and the connection rules |
| `RoomNodeGraphSO.cs` | A graph: its list of nodes and lookup by ID |
| `RoomNodeTypeSO.cs` | Room type definitions |

## Current scope

This repository contains the graph editor only. It does not generate a playable dungeon from the graphs.

## Tech

Unity 2021.1, C#, Unity Editor scripting (IMGUI), ScriptableObjects, Universal Render Pipeline
