---
title: "Exportar a Excel de verdad: informes y resumen de campañas"
tags:
  - exportacion
  - excel
  - campanas
---

# Exportar a Excel de verdad: informes y resumen de campañas

## Resumen

Los informes de campañas y las cuatro pestañas del Resumen de campaña descargan ahora un .xlsx real generado en el servidor.

## Descripción

### Contexto

Los botones "Exportar a Excel" bajaban una tabla HTML con extensión .xls y, en la exportación de partidas, el servidor no tenía método de exportación.

### Porqué

Entregar archivos auténticos (fechas e importes como números, hoja "Filtros", textos seguros) con límite de uso, tope de 2.500 filas con aviso y auditoría de cada descarga.

### Descripción

Se exporta lo que muestra cada pantalla con sus filtros: segmentación de clientes, ventas por cliente, detalle de campañas (una fila por campaña y producto más el total general), exportación de partidas y los costos, partidas, partidas finalizadas y pérdidas de cada campaña. En el camino se corrigió que la exportación de partidas mostrara la fecha y el beneficio de la partida en las columnas de la campaña. Para activarlo hay que ejecutar "Actualizar Módulo" de campañas.

## Contenido del cambio

- Nuevos métodos de exportación, 8 rutas POST y botones en las vistas.
- Pruebas del módulo actualizadas.
