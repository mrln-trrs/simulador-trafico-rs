---
id: 3SX6bNIz8Y4rDPAdtu0v
title: Conservar el motor anterior fuera de la compilación
excerpt: El motor de simulación se movió a legacy/ para trabajar primero el editor y reintegrarlo después.
status: draft
order: 2
tags: [decisión, organización, rust]
---

## Contexto

El repositorio tenía un motor de simulación (grafo, vehículos, rutas, semáforos) y un visualizador. Se reorganizó el
código para centrarse en el editor gráfico: el historial incluye el cambio «refactor legacy a otra carpeta».

## Decisión

Mover el motor a `legacy/` y dejarlo fuera de la compilación. El editor en `src/` compila solo. El motor se conserva
completo, con sus pruebas, para reintegrarlo.

## Consecuencias

- La compilación y las pruebas de `src/` no dependen del motor.
- El motor no recibe verificación del compilador mientras siga fuera: puede desactualizarse.
- No hay vehículos ni semáforos en el lienzo hasta la integración, que es el siguiente hito.
- `serde_json` y `toml` solo los usa el código de `legacy/`.
