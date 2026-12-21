---
title: "Gestión Documental: el sistema documental queda fuera del MCP y de los tokens"
tags:
  - Gestión Documental
  - MCP
  - Tokens
---

# Gestión Documental: el sistema documental queda fuera del MCP y de los tokens

## Resumen
Los módulos de organización, documental, firma electrónica y ciudadanos, y sus tablas, ya no se ofrecen ni a los tokens ni al servidor MCP.

## Descripción

### Contexto
El sistema de gestión documental maneja documentos cifrados, firmas y datos de ciudadanos que no deben ser accesibles por una integración externa.

### Porqué
Cumple RF-037 y RF-098 (ADR-0037 y ADR-0040): la exposición por token o por MCP quedaría fuera de la política de acceso del módulo.

### Qué cambió
- La lista de módulos excluidos de los tokens incluye ahora `ciudadanos`, `documental`, `firmaElectronica` y `organizacion`.
- La lista negra de tablas del MCP bloquea las familias `organizacion_*`, `documental_*`, `firma_electronica_*` y `portal_*`.
- Se comprobó por línea de comandos que la matriz de tokens y el descubrimiento del MCP no ofrecen esos módulos, que las 41 tablas de la especificación quedan bloqueadas y que las tres suites que leen esas listas siguen en verde (499 casos OK, 0 fallos).

Los módulos `ciudadanos` y `firmaElectronica` aún no existen: solo se comprobó que están en la lista. Detalle técnico: `docs/history/2026-12-07_sgd-task-036-excluir-documental-del-mcp--tester.md`.
