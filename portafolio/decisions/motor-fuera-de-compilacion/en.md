---
id: 3SX6bNIz8Y4rDPAdtu0v
title: Keep the earlier engine outside the build
excerpt: The simulation engine was moved to legacy/ to work on the editor first and reintegrate it later.
status: draft
order: 2
tags: [decisión, organización, rust]
---

## Context

The repository had a simulation engine (graph, vehicles, routes, signals) and a viewer. The code was reorganized to
focus on the graphical editor: the history includes the commit «refactor legacy a otra carpeta».

## Decision

Move the engine to `legacy/` and leave it out of the build. The editor in `src/` compiles on its own. The engine is
kept whole, with its tests, to be reintegrated.

## Consequences

- Building and testing `src/` does not depend on the engine.
- The compiler does not check the engine while it stays out: it may fall out of date.
- There are no vehicles or signals on the canvas until the integration, which is the next milestone.
- `serde_json` and `toml` are used only by the `legacy/` code.
