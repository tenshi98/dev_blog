---
title: Correcciones de seguridad y validación en el código compartido
tags: [seguridad, validacion, pruebas]
---

## Descripción

Primera tanda de correcciones de las pruebas adversariales, centrada en las librerías comunes: así cada arreglo alcanza a todos los módulos que las usan.

- Los formularios rechazan emoji, UTF-8 roto y textos hechos solo de caracteres invisibles. La auditoría sustituye esos caracteres en lugar de perder el evento.
- Un campo obligatorio vacío responde 400 en vez de 500.
- Solo los niveles de permiso 1 a 4 conceden acceso.
- La verificación de firmas PDF ya no se confunde con texto del firmante ni se bloquea con árboles de páginas repetidos.
- Las plantillas de correo y el editor de documentos limitan anidación y atributos.

No hay cambios de base de datos.
