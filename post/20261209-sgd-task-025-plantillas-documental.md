---
title: "Gestión Documental: plantillas de documento"
tags:
  - Gestión Documental
  - Plantillas
---

# Gestión Documental: plantillas de documento

## Descripción

Nueva pantalla de **Plantillas Documentales** en el backoffice, para dejar preparados textos reutilizables que luego se usan al redactar un documento.

**Qué hace.** Muestra un listado con filtros por nombre, tipo documental y estado, y permite crear, ver, editar y borrar plantillas. De cada plantilla se define el nombre, el tipo documental al que corresponde (opcional), el cuerpo del texto, escrito con un editor con formato, y si está activa o inactiva. El listado muestra además quién la creó y cuándo.

**Reglas.** El nombre no se puede repetir y lleva de 3 a 120 caracteres. El cuerpo se limpia antes de guardarse: se quitan scripts, formularios, estilos y enlaces peligrosos, y solo se conserva el formato permitido (párrafos, listas, tablas, negrita, enlaces e imágenes incrustadas). Si el cuerpo queda vacío después de la limpieza, o pesa más de 5 MiB, no se guarda. El creador es siempre el usuario que inicia sesión y la fecha la pone el sistema. Una plantilla que es la plantilla por defecto de un tipo documental no se puede borrar: hay que dejarla inactiva.

**Limitación.** No se probó en el navegador: el editor del cuerpo y las ventanas emergentes se verificaron solo por el código que generan.

**Estado.** Probado con 594 casos contra la base de datos, incluidos 49 intentos de inyectar código en el cuerpo.
