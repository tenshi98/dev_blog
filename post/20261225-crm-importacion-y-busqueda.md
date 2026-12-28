---
title: "CRM: importación CSV, filtros guardados y búsqueda"
tags:
  - crm
---

# CRM: importación CSV, filtros guardados y búsqueda

## Resumen

Se pueden cargar cuentas, contactos y leads desde un archivo CSV, guardar los filtros de los listados y buscar en todo el CRM desde una sola pantalla.

## Descripción

### Contexto

Los datos se ingresaban uno a uno y los filtros había que repetirlos cada vez.

### Porqué

Para migrar datos existentes y encontrar registros más rápido.

### Descripción

- Importación CSV: se sube el archivo, se indica a qué campo va cada columna y se procesa; el detalle muestra las filas omitidas o con error.
- Filtros guardados en Cuentas, Contactos, Leads, Oportunidades, Casos y Actividades, propios o compartidos.
- Búsqueda por nombre, asunto, correo o teléfono, limitada a lo que cada usuario puede ver.
- Se corrige el filtro por Estado y Origen en Leads, que no filtraba.

## Contenido del cambio

Nuevas opciones en el menú CRM Marketing: Importaciones, Filtros Guardados y Búsqueda.

## Notas

Hay que actualizar el módulo CRM y asignar los permisos nuevos. Máximo por archivo: 5 MB y 5000 filas. Pendiente de prueba en navegador.
