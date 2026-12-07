---
id: Pz5GaKyzIiLivid0dWm1
title: Keep egui 0.27 because of egui-multiwin
excerpt: The settings window depends on egui-multiwin, which forces the project to stay on egui 0.27.
status: draft
order: 1
tags: [decisión, dependencias, egui]
---

## Context

The editor opens extra windows (the settings window) with `egui-multiwin` 0.5.2. That library has not been maintained
since May 2024 and requires egui 0.27 and winit 0.29.

## Decision

Pin `egui` and `eframe` to 0.27 and configure Dependabot to ignore versions 0.28 or later.

## Consequences

- The project does not get improvements from newer egui versions.
- An automatic update cannot break the build.
- Moving to egui 0.37 requires replacing `egui-multiwin` with eframe's native *viewports*. This is recorded as a known
  limitation, not as finished work.
