---
title: "Gestión Documental: instalador del módulo organización"
tags:
  - Gestión Documental
  - Installer
  - Organización
---

# Gestión Documental: instalador del módulo organización

## Resumen
Nuevo `organizacionInstaller`: crea las tablas de áreas y listas de distribución, registra sus permisos y rutas y siembra la lista «Todos los usuarios». Es repetible y se desinstala limpiamente.

## Descripción

### Contexto
El Sistema de Gestión Documental necesita un módulo de organización (áreas institucionales y listas de distribución) antes de los módulos documentales.

### Porqué
Cumple RF-006 y RF-078: instalación idempotente del módulo, con permisos en la categoría «Gestión Documentación».

### Detalle
El installer (`admin/app/modules/organizacion/installer/organizacionInstaller.php`) define cinco tablas con claves foráneas, índices únicos, dos permisos y 41 rutas. Se probó por CLI en la base de desarrollo: instalar dos veces no duplica nada y desinstalar deja la base como estaba. Las columnas que apuntan a usuarios usan `int(10) unsigned` para coincidir con `usuarios_listado`, y la desinstalación borra las tablas en orden inverso por las claves foráneas.
