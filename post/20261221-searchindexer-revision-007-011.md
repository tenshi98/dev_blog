---
title: "Buscador: correcciones de seguridad y robustez tras la revisión de las pantallas"
tags:
  - searchindexer
  - seguridad
---

# Buscador: correcciones de seguridad y robustez tras la revisión de las pantallas

## Resumen

Se corrigió un fallo de seguridad en las fichas de Páginas y Dominios y se reforzaron los permisos y los bloqueos de las pantallas del buscador.

## Descripción

### Contexto

Las pantallas de Dominios, Páginas, Índice, Sinónimos y Consultas y el proceso programado de captura pasaron por una revisión.

### Porqué

La revisión encontró que las fichas de Páginas y Dominios podían ejecutar código escrito dentro de un dato guardado, y que un usuario con permiso de edición podía cambiar los controles de seguridad de los dominios.

### Descripción

- Las fichas de Páginas y Dominios muestran ahora los textos como texto, aunque contengan etiquetas.
- Cambiar el dominio de un registro o activar «Permite IP privada» exige nivel 3; con nivel 2 se rechaza («Sin permiso para esta acción») y no se guarda nada. Seguir editando la observación con nivel 2 funciona igual.
- La observación de un dominio ya se puede dejar vacía.
- El proceso de captura programada deja ahora 300 segundos de margen antes de empezar otra página (antes 120), para no pasarse del tiempo máximo.
- Borrar un dominio o un grupo de sinónimos bloquea el registro mientras se borra, y borrar un grupo que ya no existe avisa «Registro inválido».
- «Capturar ahora» libera la sesión del usuario mientras captura, para no bloquear otras pantallas, y guardar una página con datos incompletos ya no genera avisos internos.
