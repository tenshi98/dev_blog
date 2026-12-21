---
title: "Se corrige el texto con &lt; y &amp; mostrado literalmente en Ventanilla e Informe de reservas de servicios"
tags:
  - documental
  - reservas_servicios
  - fix
---

# Se corrige el texto con caracteres especiales en Ventanilla e Informe de reservas de servicios

## Resumen
Los datos con `<`, `"` o `&` ya se muestran tal cual en Ventanilla y en el informe de reservas de servicios.

## Descripción

### Contexto
Un asunto, cliente o comentario como `<b>"a"&c</b>` aparecía con entidades visibles (`&lt;b&gt;`) en lugar del texto original.

### Porqué
El framework ya escapa los datos antes de entregarlos a la vista y las vistas los volvían a escapar.

### Descripción
Las llamadas a `htmlspecialchars` de esas vistas usan ahora `double_encode=false`, el mismo patrón de Auditoría documental y del asistente de correos.

## Contenido del cambio
Ventanilla (listado, filas y detalle) e informe de reservas de servicios (listado, filas, detalle e impresión).

## Notas
Sin breaking changes ni acción requerida. Otras pantallas pueden tener el mismo defecto (ver el seguimiento del registro técnico).
