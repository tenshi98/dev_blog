---
title: "Gestión Documental: saneado del HTML del cuerpo de los documentos"
tags:
  - Gestión Documental
  - Seguridad
  - Editor de texto
---

# Gestión Documental: saneado del HTML del cuerpo de los documentos

## Resumen
Nuevo helper `FunctionsDocumentalHtml`: limpia el texto con formato que escribe el usuario en el editor para que no pueda ejecutar código ni cargar contenido externo, obtiene su texto plano y calcula su huella para detectar cambios.

## Descripción

### Contexto
El cuerpo de un documento se escribe con un editor con formato, se muestra en pantalla y se convierte a PDF. Es contenido del usuario y debe tratarse como no confiable.

### Porqué
Cumple RF-024, RF-026 y RF-088 y la regla de seguridad del módulo: el HTML del editor se sanea con lista blanca al guardar y al generar el PDF, y las imágenes solo se admiten incrustadas (PNG, JPEG o GIF).

### Detalle
Solo se conserva el formato permitido (párrafos, negrita, cursiva, subrayado y tachado, listas, tablas, títulos, citas, enlaces http, https y mailto, imágenes incrustadas y colores, tamaños, tipografías, alineación y sangrías). Todo lo demás desaparece: scripts, marcos, formularios, eventos, enlaces `javascript:` (también disfrazados), estilos con direcciones o expresiones y comentarios. Los enlaces se abren con `noopener noreferrer`. Aplicar el saneado dos veces da el mismo resultado, y dos textos equivalentes producen la misma huella. El helper rechaza con un error el contenido que supera 5 MiB, tiene más de 32 niveles de anidación o no es UTF-8. Las tildes, la eñe y los emojis se conservan. Se verificó con 514 casos de prueba, un corpus de ataques conocidos, 13 mutaciones deliberadas y una comprobación en un navegador sin interfaz.
