---
title: "Listas dependientes, resumen del instalador y remitentes de casillas: tres correcciones de escape"
tags:
  - formularios
  - seguridad
  - fix
---

# Listas dependientes, resumen del instalador y remitentes de casillas: tres correcciones de escape

## Resumen
Las listas desplegables dependientes ya no pueden romper la página con textos raros, el resumen del instalador protege los datos que muestra y el campo "Remitentes permitidos" de las casillas de correo vuelve a mostrar su contenido.

## Descripción

### Contexto
Quedaban tres defectos de la revisión anterior: los datos de las listas dependientes se escribían dentro de un script con muy poca protección, el resumen del instalador mostraba sin proteger los datos escritos por quien instala y el formulario de edición de casillas mostraba vacío el campo de remitentes permitidos (y el detalle decía "Todos" aunque hubiera remitentes).

### Porqué
Un texto con `</script>`, una barra invertida, un salto de línea o una comilla podía romper el script o ejecutar código; y un dato leído de forma incorrecta dejaba el campo de remitentes en blanco, con el riesgo de guardarlo así.

### Descripción
Las listas dependientes entregan sus datos como JSON seguro y muestran el texto original (antes mostraban `&lt;` o fallaban). El valor preseleccionado también se entrega de forma segura. El resumen del instalador escapa cada dato según donde se imprime. El formulario y el detalle de casillas decodifican el filtro de remitentes antes de leerlo y escapan lo que imprimen.

## Contenido del cambio
`UIFormInputs` y la plantilla `formSelectInputScript_1`, `installer-summary` y las dos vistas de casillas de `asistenteCorreos`; documentación de escape y de formularios.

## Notas
Sin breaking changes. Con datos normales el select dependiente se comporta igual; con símbolos ahora muestra el texto correcto. Pendiente de revisión visual en navegador.
