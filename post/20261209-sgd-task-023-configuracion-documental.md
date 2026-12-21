---
title: "Gestión Documental: configuración global"
tags:
  - Gestión Documental
  - Configuración
---

# Gestión Documental: configuración global

## Descripción

Nueva pantalla de **Configuración Documental** en el backoffice, que reúne en un solo registro los ajustes del módulo.

**Qué hace.** Muestra la configuración vigente en un resumen por secciones: identidad visual (colores, tipografía y dos logos), formato del documento (márgenes, sangría, índice y textos de encabezado y pie), adjuntos (tamaño máximo, total por documento y extensiones), semáforo de vencimiento, marca de agua, correo y firma, y respaldos y zona horaria. Quien tiene permiso de edición puede cambiar los valores y subir o quitar los logos. No se puede crear ni borrar la configuración: es única.

**Reglas.** Los valores se validan antes de guardar (colores, rangos, extensiones no ejecutables, zona horaria y direcciones https). Cada cambio queda en la auditoría con el valor anterior y el nuevo.

**Limitación.** Un texto o dirección opcional que ya tiene valor no se puede dejar vacío desde esta pantalla.

**Estado.** Probado con 302 casos contra la base de datos.
