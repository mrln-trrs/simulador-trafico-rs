---
id: Pz5GaKyzIiLivid0dWm1
title: Mantener egui 0.27 por egui-multiwin
excerpt: La ventana de configuración depende de egui-multiwin, que obliga a quedarse en egui 0.27.
status: draft
order: 1
tags: [decisión, dependencias, egui]
---

## Contexto

El editor abre ventanas adicionales (la de configuración) con `egui-multiwin` 0.5.2. Esa biblioteca no recibe
mantenimiento desde mayo de 2024 y exige egui 0.27 y winit 0.29.

## Decisión

Fijar `egui` y `eframe` en 0.27 y configurar Dependabot para ignorar las versiones 0.28 o superiores.

## Consecuencias

- El proyecto no recibe las mejoras de versiones nuevas de egui.
- Se evita que una actualización automática rompa la compilación.
- Subir a egui 0.37 exige reemplazar `egui-multiwin` por los *viewports* nativos de eframe. Está anotado como
  limitación conocida, no como trabajo hecho.
