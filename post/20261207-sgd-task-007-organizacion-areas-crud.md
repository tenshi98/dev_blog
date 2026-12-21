---
title: "Gestión Documental: administración de áreas"
tags:
  - Gestión Documental
  - Organización
  - Áreas
---

# Gestión Documental: administración de áreas

## Resumen
Nueva pantalla de administración de áreas del organigrama: listado con filtros, ficha con pestañas, alta, edición, cambio de área padre y borrado, con su suite de pruebas.

## Descripción

### Contexto
El organigrama es la base de la política de remisión y de las listas de distribución. Hasta ahora existían las tablas y los helpers, pero no había forma de gestionar las áreas desde el backoffice.

### Porqué
Permite mantener la estructura de áreas sin tocar la base de datos: cada área tiene nombre, siglas, área padre, política de remisión (solo su área, su área y subáreas, o cualquier área) y estado.

### Detalle
Controlador `organizacionAreas` con listado de carga incremental, ficha Resumen (datos, edición y pestaña de usuarios), alta, edición y borrado. El nivel se calcula en el servidor: las áreas raíz son nivel 1 y el máximo es 10. Al mover un área se recalculan los niveles de todo su subárbol; no se permite moverla bajo sí misma ni bajo sus descendientes, y un padre nuevo debe estar activo. Las siglas son de 2 a 10 caracteres en mayúsculas y dígitos, y el nombre no puede repetirse entre áreas hermanas. No se puede borrar un área con subáreas, usuarios asignados, listas ni documentos asociados: se pide inactivarla. Las acciones respetan el nivel de permiso (ver, editar, borrar, crear). La pestaña de usuarios de la ficha quedará operativa con la gestión de pertenencias (tarea siguiente).
