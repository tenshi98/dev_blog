---
title: "Gestión Documental: numeración de documentos verificada"
tags:
  - Gestión Documental
  - Numeración
---

# Gestión Documental: numeración de documentos verificada

## Descripción

Se completaron las pruebas del helper de numeración `FunctionsDocumentalNumeracion` contra la base de datos real (amplía `20261209-sgd-task-018-numeracion-documental`).

**Resultado.** Los números salen consecutivos y sin repetirse, el contador se reinicia cada año cuando el tipo lo pide, los tipos especiales usan un contador sin área y dos envíos simultáneos se esperan entre sí en lugar de recibir el mismo número. Las 117 pruebas pasan.

**Pendiente.** Los tipos especiales deberían usar un formato sin siglas de área; hoy el tipo especial de fábrica produce un guion inicial (`-ESP-2026-0001`).
