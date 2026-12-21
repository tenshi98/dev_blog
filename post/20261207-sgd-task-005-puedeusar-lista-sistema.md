---
title: "Gestión Documental: listas de sistema solo para autorizados"
tags:
  - Gestión Documental
  - Organización
  - Helper
---

# Gestión Documental: listas de sistema solo para autorizados

## Resumen
`FunctionsOrganizacionListas::puedeUsar` ya no permite al creador de una lista de sistema usarla si no consta como autorizado.

## Descripción

### Contexto
La lista «Todos los usuarios» se crea con el usuario 1 como creador, y la regla general dejaba a ese usuario usarla sin autorización.

### Porqué
La lista de sistema debe ser usable solo por los autorizados, sin excepción para su creador.

### Detalle
En listas de sistema la regla de creador no aplica; el resto de listas no cambia. La suite suma casos con una lista de sistema propia de prueba (creador, tercero y autorizado explícito) y quedó en verde con 81 casos.
