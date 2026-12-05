---
title: "Asistente de correos: pruebas de Reglas y versionado"
tags:
  - asistente-correos
  - testing
---

# Asistente de correos: pruebas de Reglas y versionado

## Descripción

Nueva suite `asistenteCorreosReglasTesting` (TASK-015.12 y 015.18) con 236 casos, todos en verde. Comprueba que una fila de automatización no se edita por la pantalla de Reglas, que el JSON inválido y los ids manipulados se rechazan con 400, que cada guardado crea una versión, que la 51ª recorta a 50, que restaurar crea una versión nueva y aplica la elegida, y que un contenido inválido no se restaura.

Las pruebas ejecutan el controlador real y dejan la base de datos como la encontraron. No se detectaron defectos.
