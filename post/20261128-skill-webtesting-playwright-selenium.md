---
title: "Pruebas en navegador con Playwright y Selenium"
tags:
  - testing
  - playwright
  - selenium
  - documentacion
---

# Pruebas en navegador con Playwright y Selenium

## Resumen

Se instala Playwright de forma global y se documenta, junto a Selenium, cuándo y cómo usar cada herramienta para capturas y pruebas web. El flujo vive en una nueva skill `webtesting`, referenciada desde `AGENTS.md`.

## Descripción

### Contexto

Solo había Selenium y navegadores en el sistema; no existía una guía sobre qué usar para capturas o comprobaciones visuales.

### Porqué

Que al pedir una captura o prueba en navegador se sepa qué herramienta usar y cómo, sin repetir la investigación.

### Descripción

- Playwright 1.65.1 instalado globalmente, usando el Chromium del sistema.
- Nueva skill `skills/webtesting/SKILL.md` con criterio de elección, plantillas, login del backoffice y reglas de credenciales.
- Referencia en `AGENTS.md` §5 e inventario de `skills/README.md`.

## Contenido del cambio

Playwright es la opción por defecto; Selenium con chromedriver queda como alternativa. Ambas se ejecutan en modo headless desde fuera del proyecto, y las capturas se dejan fuera del repositorio salvo petición expresa.

## Notas

Sin breaking changes ni acción requerida. Si cambia la versión de Node con fnm, reinstalar Playwright global.
