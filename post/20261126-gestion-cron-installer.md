---
title: "Instalador del módulo cron"
tags:
  - cron
  - sdd
  - administracion
---

# Instalador del módulo cron

## Resumen

Se creó el instalador del módulo `cron`, con sus dos tablas, sus permisos y sus rutas. Todavía no se ha instalado en ninguna base de datos.

## Descripción

### Contexto

El motor de tareas programadas ya tenía sus helpers de expresiones y de escaneo, pero el módulo no se podía instalar.

### Porqué

Sin instalador no existen las tablas de jobs y de ejecuciones, ni las entradas de menú para administrarlos.

### Descripción

`cronInstaller` crea `cron_jobs` y `cron_ejecuciones` con sus índices (re-ejecutable sin perder datos) y registra dos permisos: Cron - Jobs (ver, activar, editar frecuencia y ejecutar) y Cron - Ejecuciones (historial, solo lectura). Al terminar la instalación pide al runner sincronizar los archivos cron de los módulos; si eso falla, solo lo registra y la instalación sigue confirmada.

## Contenido del cambio

Nuevo archivo `admin/app/modules/cron/installer/cronInstaller.php`. Las pantallas y el runner llegan en tareas posteriores; hasta entonces las rutas apuntan a controladores aún inexistentes.

## Notas

Falta la prueba de instalación real en el entorno de desarrollo.
