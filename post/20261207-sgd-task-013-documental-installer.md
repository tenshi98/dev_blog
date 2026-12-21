---
title: "Gestión Documental: instalador del módulo documental"
tags:
  - Gestión Documental
  - Installer
  - Documental
---

# Gestión Documental: instalador del módulo documental

## Resumen
Nuevo `documentalInstaller`: crea las doce tablas de la primera fase, registra ocho permisos con sus rutas y siembra la configuración global y los siete tipos documentales por defecto. Es repetible y se desinstala limpiamente.

## Descripción

### Contexto
Tras el módulo de organización (áreas y listas de distribución), el Sistema de Gestión Documental necesita su módulo central: configuración, tipos, plantillas, numeración, documentos, destinatarios, archivos, versiones, bandejas, recorrido y auditoría.

### Porqué
Cumple los requisitos de instalación idempotente del módulo (RF-027, RF-044, RF-060, RF-094, RF-096) y deja listas las tablas y permisos sobre los que se implementarán los controladores.

### Detalle
El installer (`admin/app/modules/documental/installer/documentalInstaller.php`) define doce tablas con claves foráneas hacia usuarios y áreas, índices únicos y no únicos, ocho permisos de la categoría «Gestión Documentación» y 104 rutas. Siembra una fila de configuración y siete tipos (Memorándum, Circular, Informe, Resolución, Oficio, Asignación de números y Documento recibido). Se probó por CLI en la base de desarrollo, con `organizacion` instalada: instalar dos veces no duplica nada y desinstalar deja la base como estaba. Varias rutas declaradas se ajustarán cuando se implemente cada controlador.
