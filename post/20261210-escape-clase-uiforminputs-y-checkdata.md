---
title: "Campos ocultos, ayudas y listas de los formularios ya no duplican ni dejan pasar símbolos"
tags:
  - formularios
  - seguridad
  - fix
---

# Campos ocultos, ayudas y listas de los formularios ya no duplican ni dejan pasar símbolos

## Resumen
Los campos ocultos, los textos de ayuda, los globos de información y las opciones de las listas desplegables muestran y reenvían los textos con `<`, comillas o `&` tal como se escribieron, y los avisos de configuración de los campos ya no pueden ejecutar código.

## Descripción

### Contexto
Tras arreglar las plantillas de los campos, quedaban cuatro restos en la clase que los genera: los campos ocultos, la ayuda y el globo de información volvían a escapar los datos (se veía `&lt;`), las opciones de las listas no se escapaban cuando el texto no venía del sistema, y los avisos de configuración imprimían el nombre del campo y el valor sin proteger. Además, una pantalla de pruebas de funciones daba "Hay diferencias" al comparar textos iguales con `<` o comillas.

### Porqué
Escapar una sola vez, según el origen del dato, evita ver código en pantalla y cierra una vía de inyección que hoy no se puede alcanzar con las pantallas actuales, pero sí con una pantalla futura que pasara un dato sin proteger.

### Descripción
La clase de campos escapa una sola vez los textos de los campos ocultos, la ayuda, el globo de información y las opciones de las listas. Los avisos de configuración escapan el nombre del campo, el valor fallido y las etiquetas. Cinco pantallas de correo dejan de decodificar los valores, el instalador escapa sus datos de sesión antes de reenviarlos y la pantalla de pruebas de funciones compara ambos lados con el mismo criterio.

## Contenido del cambio
`UIFormInputs`, `FunctionsDataValidations`, cinco vistas de correo, dos del instalador y `testeos-funciones`.

## Notas
Sin breaking changes. Las etiquetas de las opciones ya no interpretan HTML (no había ninguna que lo usara). Pendiente de revisión visual en navegador.
