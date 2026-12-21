---
title: "Gestión Documental: usuarios autorizados de las listas de distribución"
tags:
  - Gestión Documental
  - Organización
  - Listas de distribución
---

# Gestión Documental: usuarios autorizados de las listas de distribución

## Resumen
Desde la ficha de una lista restringida ya se puede indicar qué usuarios están autorizados a usarla, incluida la lista del sistema «Todos los usuarios».

## Descripción

### Contexto
Las listas de distribución tenían su pestaña de autorizados, pero todavía no cargaba nada, y por eso nadie podía usar una lista restringida.

### Porqué
Algunas listas, sobre todo «Todos los usuarios», no deben estar al alcance de cualquiera: solo pueden usarlas las personas que se autoricen expresamente.

### Detalle
En la pestaña Autorizados se ve la tabla con el nombre, el correo y el estado de cada usuario autorizado. Para agregar a alguien se elige de una lista de usuarios activos que todavía no están autorizados en esa lista; para quitarle el permiso basta con borrarlo de la tabla. En una lista propia, esto lo hace su creador o un administrador de nivel 4; en la lista del sistema, solo un administrador de nivel 4. Solo las listas restringidas admiten autorizados, y no se puede autorizar dos veces al mismo usuario. Apenas un usuario queda autorizado, ya puede usar la lista restringida al preparar un documento; al quitarlo, deja de poder usarla. Un autorizado no se edita: se quita y se vuelve a agregar. El instalador del módulo conserva tres rutas sin uso de esta pestaña (queda reportado como pendiente).
