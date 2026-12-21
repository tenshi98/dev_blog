---
title: "Documentado el módulo documental de la Fase 1 y detectados dos defectos al verificarlo"
tags:
  - documental
  - documentacion
  - sistema-gestion-documental
---

# Documentado el módulo documental de la Fase 1 y detectados dos defectos al verificarlo

## Resumen
El módulo `documental` ya tiene README, fila en el inventario de módulos y entrada en el mapa de arquitectura. Al recorrerlo de punta a punta por CLI aparecieron dos defectos que las pruebas no veían, por lo que el cierre de la Fase 1 queda pendiente.

## Descripción

### Contexto
La Fase 1 del sistema de gestión documental (organización, base documental, cifrado, trazabilidad y bandejas) estaba implementada y probada módulo a módulo, pero sin documentación de conjunto ni verificación de extremo a extremo.

### Porqué
Cerrar la fase exige que la documentación coincida con el código y que el flujo completo funcione.

### Descripción
- `admin/app/modules/documental/README.md`: estructura, 12 tablas, 8 permisos y 75 rutas de la categoría 7, bandejas, numeración, cifrado en reposo, auditoría y recorrido, zona horaria, helpers y limitaciones.
- `docs/architecture/core/modules-inventory.md` y `docs/architecture/README.md`: alta del módulo y de sus tablas y helpers.
- Recorrido por CLI con dos usuarios: redactar, adjuntar con cifrado, enviar con numeración, abrir, informar, reasignar, archivar, desarchivar, descargar el adjunto, ver recorrido y auditoría, y buscar documentos. Todo funcionó salvo la lista de bandejas, que siempre responde error 400 porque pide más filas de las que el helper acepta (2500 frente a 200). Además, la ficha de configuración omite una opción obligatoria de un selector y falla con el nivel de errores real del sistema.

## Contenido del cambio
El módulo queda documentado y sus 22 suites pasan (6 280 casos), pero el recorrido real mostró que las suites no cubrían la combinación de configuración real y vistas. Los dos defectos se corrigen en una tarea aparte y después se repite la verificación de cierre.
