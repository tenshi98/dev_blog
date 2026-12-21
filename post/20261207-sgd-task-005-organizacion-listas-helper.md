---
title: "Gestión Documental: helper de listas de distribución"
tags:
  - Gestión Documental
  - Organización
  - Helper
---

# Gestión Documental: helper de listas de distribución

## Resumen
Nuevo helper `FunctionsOrganizacionListas` que calcula los miembros de una lista y decide quién puede usarla o administrarla, con su suite de pruebas.

## Descripción

### Contexto
Las listas de distribución agrupan usuarios y áreas, y los miembros se calculan al enviar. Hacía falta una única fuente de esas reglas antes de construir el resolutor de destinatarios.

### Porqué
Cumple las reglas de listas: la lista «Todos los usuarios» devuelve solo usuarios activos y solo la usan los autorizados, las demás son de uso libre, y solo el creador o un usuario con nivel 4 administra listas ajenas.

### Detalle
`FunctionsOrganizacionListas` (`vendors/application/functions_commons/`) ofrece `miembrosEfectivos`, `puedeUsar` y `puedeAdministrar`. Los miembros de tipo área y subáreas se resuelven con el helper del árbol de áreas, sin repetir usuarios y contando solo pertenencias y usuarios activos. Ante datos inválidos, listas inexistentes o fallos de consulta responde de forma conservadora (lista vacía o falso). La suite `FunctionsOrganizacionListasTesting` (4 pruebas, 74 casos) usa datos propios que borra al terminar y los usuarios existentes solo en lectura; se ejecutó por CLI sobre la base de desarrollo y salió en verde.
