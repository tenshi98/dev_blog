---
title: "Gestión Documental: ajustes a los miembros de las listas"
tags:
  - Gestión Documental
  - Organización
  - Listas de distribución
---

# Gestión Documental: ajustes a los miembros de las listas

## Resumen
El buscador de usuarios de las listas ya está registrado en el instalador y solo responde a quien puede administrar la lista.

## Descripción

### Contexto
La entrega de miembros de lista dejó pendiente registrar las rutas de búsqueda en el instalador.

### Porqué
Sin esas rutas el buscador no funcionaba, y abierto a cualquiera con permiso permitía listar nombres y correos de todos los usuarios activos.

### Detalle
El módulo de organización registra ahora las rutas de búsqueda de usuarios y de árbol de áreas, y deja de registrar tres rutas sin uso. La búsqueda exige indicar la lista y que el usuario sea su creador o administrador de nivel 4. La documentación de la base de datos describe los tres tipos de miembro: usuario, área y área con subáreas. Las instalaciones existentes deben usar «Actualizar Módulo» para recibir las rutas nuevas.
