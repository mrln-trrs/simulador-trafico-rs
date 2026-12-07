---
id: V0HEo69OiXq3EIXExnxm
title: Compiled editor and earlier engine
excerpt: How the graphical editor that compiles today is organized, what the simulation engine in legacy/ contains and how the two are meant to be joined.
status: draft
order: 1
tags: [arquitectura, rust, egui]
---

## Two parts in the repository

The repository has two blocks of code. Only the first is part of the build.

```mermaid
flowchart LR
    subgraph Compiled["src/ (compiled)"]
        app["app: startup, runtime, clock"]
        ui["ui/screens: menu and simulator"]
    end
    subgraph Legacy["legacy/ (not compiled)"]
        model["model: graph, vehicles, signals"]
        sim["simulation: tick engine, routing, metrics"]
        integ["integration: snapshots, deltas, commands"]
        gen["generation and persistence"]
    end
    app --> ui
    Legacy -. "to be integrated" .-> Compiled
```

## The editor (`src/`)

- `main.rs` only calls `simulador_trafico::run()`, defined in `app/bootstrap.rs`.
- `app/` holds startup, the window runtime and a fixed-step clock (`FixedStepClock`) that accumulates time and returns
  how many ticks belong to each frame. It is meant to drive the engine.
- `ui/screens/menu/` holds the interface settings.
- `ui/screens/simulator/` is the main screen, split by responsibility:
  - `canvas/`: infinite grid, camera (viewport) and draw cache.
  - `tools/`: one tool per file (road, building, inspect, delete, edit).
  - `geom/`: angles, distances, collisions and ear-clipping triangulation.
  - `bars/`, `components/`, `windows/` and `state/`: bars, side panel, settings window and persistent window state.

Partial deletion of roads and buildings uses polygon boolean operations from `clipper2-rust`.

## The earlier engine (`legacy/`)

It is organized in layers with one dependency rule: the model depends on nothing; the simulation depends on the model;
the interface depends on the integration layer.

- `model/`: directed road graph (nodes, segments and lanes), vehicles, signals and invariants.
- `simulation/`: discrete tick engine, shortest routes with Dijkstra, metrics and conflicts.
- `integration/`: snapshots, deltas, events and commands between engine and viewer.
- `generation/` and `persistence/`: scenarios and JSON saving.

The file `documentation/architecture.md` describes this layered structure. Those layers are now in `legacy/`, not in
`src/`.

## What is missing

The engine is not connected to the editor. The next milestone, according to the README, is to integrate it, add
playback controls (start, pause, reset, step by tick) and draw vehicles and signals. Until then the project is a
road-network editor, not a complete simulator.
