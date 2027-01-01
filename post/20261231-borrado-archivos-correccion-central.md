---
title: Al quitar un archivo solo se borra el de la ficha
tags: [seguridad, archivos]
---

## Descripción

Al quitar la imagen o el archivo de un registro, la plataforma borraba la ruta que llegaba en la petición. Ahora la lee del propio registro antes de limpiarlo, por lo que no se puede borrar el archivo de otra ficha.

- Si el registro no existe, la operación devuelve error.
- El almacenamiento local y SFTP no borra nombres que empiecen por punto, como `.htaccess`.
- Las pantallas no cambian.

Las suites de pruebas todavía no se han ejecutado.
