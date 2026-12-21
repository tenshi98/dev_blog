---
title: "Los formularios ya no muestran caracteres raros al editar textos con símbolos"
tags:
  - formularios
  - fix
---

# Los formularios ya no muestran caracteres raros al editar textos con símbolos

## Resumen
Al abrir un formulario de edición, los textos con `<`, comillas o `&` se mostraban como `&lt;`, `&quot;` o `&amp;`; ahora se ven tal como se escribieron.

## Descripción

### Contexto
El sistema protege los datos escapando los símbolos especiales, y los campos de formulario volvían a escapar el valor, de modo que se acumulaban dos protecciones y el usuario veía el código en vez del texto.

### Porqué
Corregirlo campo por campo en cientos de pantallas era frágil; se hizo una sola vez, en las plantillas comunes de los campos.

### Descripción
Las plantillas de campos de formulario escapan el valor y la etiqueta una sola vez. La protección contra código malicioso se mantiene: los símbolos peligrosos siguen escapándose en atributos y cuadros de texto. Cinco pantallas de correo (plantillas y reglas) que compensaban el problema decodificando el texto ahora lo entregan sin tocar.

## Contenido del cambio
Plantillas de `formInput`, `formTextarea`, editor de texto, listas, selectores, horas y demás campos, más cinco vistas de plantillas y reglas del asistente de correos. Los campos ocultos no cambian.

## Notas
Sin breaking changes ni acción requerida. Pendiente de revisión visual en navegador.
