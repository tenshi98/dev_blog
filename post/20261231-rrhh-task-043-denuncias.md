---
title: "Denuncias de acoso o violencia con acceso reservado"
tags:
  - recursos-humanos
  - seguridad
---

# Denuncias de acoso o violencia con acceso reservado

## Resumen

El portal recibe denuncias selladas y solo las personas designadas las abren. Cada lectura queda anotada.

## Descripción

### Contexto

Recursos Humanos tenía las tablas y rutas de denuncias, sin pantallas.

### Porqué

Hace falta un canal reservado, que ni el superadministrador abra sin designación.

### Descripción

Portal (`/denuncias` y `/denuncias/estado`), pantallas del backoffice, pestaña de designados y plazos, y avisos sin contenido. Las pruebas están escritas y sin ejecutar.

## Contenido del cambio

Quien denuncia recibe un código que muestra solo el estado. El relato, la identidad, las notas y los archivos se guardan cerrados.

## Notas

Acción requerida: volver a aplicar `portal_trabajadores_usuario.sql` y designar personas en Configuración.
