---
title: "Gestión Documental: numeración automática de documentos"
tags:
  - Gestión Documental
  - Numeración
---

# Gestión Documental: numeración automática de documentos

## Descripción

Nuevo helper `FunctionsDocumentalNumeracion`, que asigna a cada documento enviado un número único y consecutivo, por ejemplo `GER-MEM-2026-0007`.

**Contexto.** El sistema documental debe numerar los documentos al enviarlos, con un formato que el administrador define por tipo y sin repetir ni saltar números cuando varios usuarios envían a la vez.

**Qué hace.** El formato admite los datos `{SIGLAS}` (siglas del área de origen), `{TIPO}` (prefijo del tipo), `{ANIO}` y `{SEQn}` (secuencia con n dígitos). El contador puede reiniciarse cada año o seguir sin reinicio, y los tipos especiales llevan un contador único sin área. Al pedir el siguiente número, la fila del contador se bloquea hasta que termine el envío, de modo que dos envíos simultáneos nunca reciben el mismo número.

**Estado.** El cálculo del periodo y el formato están probados (74 casos). La asignación contra la base de datos real aún no se ha probado: queda pendiente la ejecución de esas pruebas.
