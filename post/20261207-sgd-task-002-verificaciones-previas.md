---
title: "Gestión Documental: verificaciones previas de plataforma"
tags:
  - Gestión Documental
  - Verificación
---

# Gestión Documental: verificaciones previas de plataforma

## Resumen
Se verificaron las extensiones PHP, las claves de cifrado, la categoría de permisos 7, el motor cron y la premisa sobre `usuarios_listado`. No hay bloqueos para empezar la Fase 1.

## Descripción

### Contexto
El plan exigía comprobar la plataforma antes de escribir código.

### Porqué
Evitar descubrir a mitad de la implementación que falta una extensión o una clave.

### Detalle
Todo presente en el contenedor `lamp-php84`. Dos salvedades: no se abrió phpinfo desde el vhost y la entrada de crontab de `admin/cron.php` debe confirmarse en el despliegue.
