---
title: "Gestión Documental: auditoría"
tags:
  - Gestión Documental
  - Auditoría
---

# Gestión Documental: auditoría

## Descripción

Se agrega la pantalla de **Auditoría** del sistema documental: un informe de solo lectura con los eventos registrados (quién, qué, sobre qué, con qué resultado y desde qué IP).

**Consultar.** El filtro permite un rango de fechas (el día final se incluye completo), usuario, acción, entidad y resultado (éxito, rechazo o error). La tabla muestra fecha, actor, acción, entidad, identificador, resultado, IP y detalle, y carga más filas a medida que se avanza. Cada fila abre una ventana con el detalle completo, incluidos el agente de usuario y los valores antes y después del cambio.

**Exportar.** *Exportar a Excel* descarga las filas del último filtro aplicado (con un tope de filas y un límite de frecuencia por usuario) con las mismas columnas de la tabla y una hoja con los filtros usados.

**Limitaciones.** El Excel no incluye los valores antes y después ni el agente de usuario; se ven solo en el detalle. La auditoría es global: cualquier usuario con el permiso ve todos los eventos. No se probó en el navegador.

**Estado.** Probado con 228 casos contra la base de datos.
