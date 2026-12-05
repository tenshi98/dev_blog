---
title: "Asistente de correos: pruebas de las reglas por automatización"
tags:
  - asistente-correos
  - testing
---

# Asistente de correos: pruebas de las reglas por automatización

## Descripción

Nueva suite `asistenteCorreosReglasAutoTesting` (TASK-016.9) con 277 casos, todos en verde. Comprueba que personalizar una regla crea o reemplaza una sola fila de esa automatización, que restaurar la base solo borra esa personalización, que la regla global nunca se puede alcanzar ni modificar, y que los ids manipulados, las claves fuera del catálogo y el contenido inválido se rechazan con 400.

Las pruebas ejecutan el controlador real sobre automatizaciones de prueba y dejan la base de datos como la encontraron. No se detectaron defectos.
