---
id: fhNcp2uzZVq6UfkdaRZY
title: Simulador de Tráfico — editor gráfico de redes viales en Rust
excerpt: Simulador de tráfico urbano en Rust con un editor gráfico de redes viales sobre egui; el motor de simulación por ticks está escrito, pero aún no se integra al editor.
status: draft
name: Simulador de Tráfico
summary: Editor gráfico de redes viales en Rust y un motor de simulación por ticks pendiente de integrar.
projectStatus: active
stack: [Rust, egui, eframe, egui-multiwin, clipper2-rust, serde]
repoUrl: https://github.com/mrln-trrs/simulador-trafico-rs
startedAt: 2026-04-18
sections: [architecture, decisions]
---

**Simulador de Tráfico** es un proyecto en Rust para simular tráfico urbano. Hoy lo que se compila y se ejecuta es el
**editor gráfico**: un lienzo 2D donde se dibujan vías y edificios. Su estado es **experimental** (v0.1.0).

El **motor de simulación** (grafo vial, vehículos, rutas, semáforos) existe como código anterior en `legacy/`, fuera de
la compilación. Reintegrarlo al editor, con controles de reproducción y el dibujo de vehículos y semáforos, es el
siguiente hito. Todavía no se ven vehículos en el lienzo.

- **Lienzo:** rejilla infinita rotulada, desplazamiento y zoom.
- **Herramientas:** vía con ajuste magnético, edificio (polígonos cóncavos), inspección, borrado con vista previa y base de edición.
- **Geometría:** detección de colisiones entre vías y edificios, y triangulación por orejas.
- **Motor anterior:** grafo dirigido, rutas por Dijkstra, escenarios reproducibles con semillas y guardado en JSON.
- **Estado:** licencia MIT, sin integración continua y con `cargo test --lib` para las pruebas propias.

El código es público en [GitHub](https://github.com/mrln-trrs/simulador-trafico-rs), con aportes de javi-alfaro.
