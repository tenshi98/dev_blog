---
title: "Asistente de correos: vista previa del Panel más rápida con contenido hostil"
tags:
  - asistente-correos
  - panel
  - rendimiento
---

# Asistente de correos: vista previa del Panel más rápida con contenido hostil

## Descripción

### Contexto
La revisión del Panel detectó que un correo con cientos de miles de `<a` seguidos hacía que la vista previa tardara segundos o minutos.

### Qué cambió
Al limpiar las etiquetas `<meta` y `<base` de la vista previa, ahora solo se lee el principio del nombre de cada etiqueta, que es lo único que se compara. El resultado de la limpieza es el mismo que antes.

### Resultado
Un contenido de 1 MB de `<a` pasa de varios minutos a menos de 1 segundo. Un caso extremo de etiquetas anidadas sigue tardando varios segundos y termina en «no disponible»; solo se puede construir fuera de las plantillas.
