---
title: Ciudadanos y firma electrónica más estrictos
tags: [seguridad, validacion, ciudadanos, firma-electronica]
---

## Descripción

Tercera tanda de correcciones de las pruebas adversariales.

- Al cambiar el correo de una cuenta de ciudadano, queda sin verificar y se envía un código al correo nuevo.
- El mismo RUT escrito con un cero delante ya no crea una segunda cuenta.
- Al editar un formulario, la plantilla debe usar solo variables que existan como campos.
- En la firma por enlace, la identificación del certificado debe coincidir completa.
- Los datos con caracteres no válidos se rechazan con un mensaje en lugar de dar error.
- Sin un nivel de permiso válido no se muestran controles.

No hay cambios de base de datos.
