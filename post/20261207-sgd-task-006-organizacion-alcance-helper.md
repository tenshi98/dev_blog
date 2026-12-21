---
title: "Gestión Documental: helper de alcance de remisión"
tags:
  - Gestión Documental
  - Organización
  - Helper
---

# Gestión Documental: helper de alcance de remisión

## Resumen
Nuevo helper `FunctionsOrganizacionAlcance` que decide a quién puede remitir un usuario según la política de su área, ofrece el autocomplete de destinatarios y responde si un usuario es jefe de otro, con su suite de pruebas.

## Descripción

### Contexto
Cada área define si sus usuarios remiten solo dentro de ella, a su estructura o a cualquier área, y los jefes tienen más alcance. Hacía falta una única fuente de esas reglas antes de construir el envío de documentos.

### Porqué
Cumple las reglas de alcance por área: un usuario de un área restringida no puede remitir a otra, el autocomplete no muestra usuarios inactivos ni destinatarios prohibidos, y el jefe de un área padre ve a los usuarios de sus subáreas.

### Detalle
`FunctionsOrganizacionAlcance` (`vendors/application/functions_commons/`) ofrece `areasDelUsuario`, `puedeRemitir`, `buscarDestinatarios` y `jefeDe`. Reutiliza los helpers del árbol de áreas y de listas, y ante datos inválidos, usuarios sin área o políticas desconocidas responde de forma conservadora (falso o lista vacía). La suite `FunctionsOrganizacionAlcanceTesting` (5 pruebas, 144 casos) usa datos propios que borra al terminar y los usuarios existentes solo en lectura; se ejecutó por CLI sobre la base de desarrollo y salió en verde.
