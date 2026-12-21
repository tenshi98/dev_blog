---
title: "Gestión Documental: tipos de documento"
tags:
  - Gestión Documental
  - Tipos de documento
---

# Gestión Documental: tipos de documento

## Descripción

Nueva pantalla de **Tipos Documentales** en el backoffice, para definir qué clases de documento maneja la institución (memorándum, circular, informe, resolución, oficio, entre otros).

**Qué hace.** Muestra un listado con filtros y permite crear, ver, editar y borrar tipos. De cada tipo se define el nombre, un prefijo corto que aparece en el número del documento, el formato de numeración (por ejemplo `{SIGLAS}-{TIPO}-{ANIO}-{SEQ4}`), si la numeración vuelve a 1 cada año, una plantilla por defecto, si requiere firma y en qué modo (uno tras otro o todos a la vez), si admite varios remitentes, si es un tipo especial (sin área) y los días de atención por defecto. Cada tipo puede estar activo o inactivo.

**Reglas.** El nombre y el prefijo no se pueden repetir. El prefijo lleva de 2 a 10 letras mayúsculas. El formato de numeración debe llevar al menos la secuencia y el número resultante debe caber en el espacio previsto. La plantilla por defecto debe estar activa. Un tipo que ya tiene documentos, plantillas, numeración o formularios del portal asociados no se puede borrar: hay que dejarlo inactivo.

**Limitación.** Los cambios de un tipo no quedan registrados en la auditoría del módulo.

**Estado.** Probado con 636 casos contra la base de datos.
