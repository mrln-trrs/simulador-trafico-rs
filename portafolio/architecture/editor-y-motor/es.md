---
id: V0HEo69OiXq3EIXExnxm
title: Editor compilado y motor anterior
excerpt: Cómo se organiza el editor gráfico que hoy se compila, qué contiene el motor de simulación en legacy/ y cómo se pretende unirlos.
status: draft
order: 1
tags: [arquitectura, rust, egui]
---

## Dos partes en el repositorio

El repositorio tiene dos bloques de código. Solo el primero forma parte de la compilación.

```mermaid
flowchart LR
    subgraph Compilado["src/ (compilado)"]
        app["app: arranque, runtime, reloj"]
        ui["ui/screens: menú y simulador"]
    end
    subgraph Legacy["legacy/ (no compilado)"]
        model["model: grafo, vehículos, semáforos"]
        sim["simulation: motor por ticks, rutas, métricas"]
        integ["integration: snapshots, deltas, comandos"]
        gen["generation y persistence"]
    end
    app --> ui
    Legacy -. "pendiente de integrar" .-> Compilado
```

## El editor (`src/`)

- `main.rs` solo llama a `simulador_trafico::run()`, definido en `app/bootstrap.rs`.
- `app/` contiene el arranque, el runtime de ventanas y un reloj de paso fijo (`FixedStepClock`) que acumula tiempo y
  entrega cuántos ticks corresponden a cada fotograma. Está pensado para conducir el motor.
- `ui/screens/menu/` guarda los ajustes de interfaz.
- `ui/screens/simulator/` es la pantalla principal y se divide por responsabilidad:
  - `canvas/`: rejilla infinita, cámara (viewport) y caché de dibujo.
  - `tools/`: una herramienta por archivo (vía, edificio, inspección, borrado, edición).
  - `geom/`: ángulos, distancias, colisiones y triangulación por orejas.
  - `bars/`, `components/`, `windows/` y `state/`: barras, panel lateral, ventana de configuración y estado
    persistente de la ventana.

El borrado parcial de vías y edificios usa operaciones booleanas de polígonos de `clipper2-rust`.

## El motor anterior (`legacy/`)

Está organizado por capas, con una regla de dependencias: el modelo no depende de nada; la simulación depende del
modelo; la interfaz depende de la capa de integración.

- `model/`: grafo vial dirigido (nodos, tramos y carriles), vehículos, semáforos e invariantes.
- `simulation/`: motor discreto por ticks, rutas más cortas con Dijkstra, métricas y conflictos.
- `integration/`: snapshots, deltas, eventos y comandos entre motor y visualizador.
- `generation/` y `persistence/`: escenarios y guardado en JSON.

El documento `documentation/architecture.md` describe esta estructura por capas. Esas capas están hoy en `legacy/`,
no en `src/`.

## Qué falta

El motor no está conectado al editor. El siguiente hito, según el README, es integrarlo, añadir controles de
reproducción (iniciar, pausar, reiniciar, avanzar por tick) y dibujar vehículos y semáforos. Hasta entonces el
proyecto es un editor de redes viales, no un simulador completo.
