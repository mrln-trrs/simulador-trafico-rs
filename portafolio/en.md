---
id: fhNcp2uzZVq6UfkdaRZY
title: Traffic Simulator — graphical road-network editor in Rust
excerpt: Urban traffic simulator in Rust with a graphical road-network editor built on egui; the tick-based simulation engine is written but not yet integrated into the editor.
status: draft
name: Traffic Simulator
summary: Graphical road-network editor in Rust and a tick-based simulation engine still to be integrated.
projectStatus: active
stack: [Rust, egui, eframe, egui-multiwin, clipper2-rust, serde]
repoUrl: https://github.com/mrln-trrs/simulador-trafico-rs
startedAt: 2026-04-18
sections: [architecture, decisions]
---

**Traffic Simulator** is a Rust project to simulate urban traffic. What compiles and runs today is the **graphical
editor**: a 2D canvas where roads and buildings are drawn. Its status is **experimental** (v0.1.0).

The **simulation engine** (road graph, vehicles, routes, traffic signals) exists as earlier code in `legacy/`, outside
the build. Bringing it back into the editor, with playback controls and drawing of vehicles and signals, is the next
milestone. No vehicles are shown on the canvas yet.

- **Canvas:** labelled infinite grid, panning and zoom.
- **Tools:** road with snapping, building (concave polygons), inspect, delete with preview, and an edit tool base.
- **Geometry:** collision detection between roads and buildings, and ear-clipping triangulation.
- **Earlier engine:** directed graph, Dijkstra routing, seed-reproducible scenarios and JSON saving.
- **Status:** MIT license, no continuous integration, and `cargo test --lib` for the project's own tests.

The code is public on [GitHub](https://github.com/mrln-trrs/simulador-trafico-rs), with contributions from javi-alfaro.
