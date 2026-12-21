---
title: "Respaldos del módulo documental"
tags:
  - sistema-gestion-documental
  - documental
  - respaldos
---

# Respaldos del módulo documental

## Resumen
El módulo documental ya tiene el componente que genera respaldos: vuelca la base, junta los archivos cifrados del periodo en un ZIP con un manifiesto de verificación y gestiona las solicitudes de los usuarios.

## Descripción

### Contexto
La tabla de respaldos y los ajustes de carpeta y retención existían, pero nada creaba los respaldos.

### Porqué
El pliego exige un respaldo diario y la posibilidad de pedir uno por periodo y descargarlo, sin exponer claves ni abrir los archivos cifrados.

### Descripción
`FunctionsDocumentalRespaldo` resuelve una carpeta de respaldos protegida (la configurada si es válida o la de defecto), vuelca las tablas del sistema sin dejar la clave de la base en el listado de procesos, empaqueta el volcado y los archivos cifrados con un manifiesto SHA-256, registra solicitudes (una por usuario, máximo 366 días), las procesa dejando hash y fecha de caducidad, y borra los vencidos. Detalle técnico en `docs/history/2026-12-14_sgd-task-060-helper-documental-respaldo--developer.md`.

## Contenido del cambio
Una suite de 140 casos cubre el comportamiento, incluida la restauración del volcado en una base vacía. El aviso por correo de "respaldo listo" aún no sale: requiere habilitar ese caso en el helper de correo (tarea siguiente). Las pantallas y los procesos programados llegan en las tareas siguientes.

## Nota posterior (2026-12-14): caso `documental_respaldo_listo` en FunctionsDocumentalCorreo

`FunctionsDocumentalCorreo::enviar` rechazaba `documental_respaldo_listo` (faltaba en `$casos`), por lo que el aviso de `FunctionsDocumentalRespaldo::procesar` nunca salia. Corregido anadiendo el caso a `$casos` (plantilla y configuracion de TASK-093 ya existian). Se ajusto `enviar_caso_aviso_en_lista` de `FunctionsDocumentalCorreoTesting` (ahora acepta el caso y rechaza `ciudadano_activacion`). Validacion por CLI (lamp-php84, www-data; no desde la UI de sistemaTesteos): Correo 46 casos y Respaldo 140 casos, 0 fallos; BD sin rastros.
