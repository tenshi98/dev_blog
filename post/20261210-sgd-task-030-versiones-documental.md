---
title: "Gestión Documental: historial de versiones y reversión"
tags:
  - Gestión Documental
  - Documentos
---

# Gestión Documental: historial de versiones y reversión

## Descripción

Se agrega la pestaña **Versiones** del documento: lista cada versión (número, tipo, comentario, usuario y fecha), marca la vigente y permite ver el contenido de cada una.

**Revertir.** Quien edita el documento (el responsable, en elaboración) puede volver a una versión anterior con un comentario opcional. No se borra nada: se crea una versión nueva con el texto de la elegida, por lo que el historial queda completo. Solo se restaura el texto; el asunto sigue siendo el actual.

**Qué no se puede revertir.** La versión vigente, las versiones de PDF o de firma y las que ya no tienen su archivo activo.

**Seguridad.** Quien no puede ver el documento recibe «Registro inexistente». El texto se vuelve a depurar al mostrarlo y al revertir, y se muestra en un marco aislado. Si el archivo fue alterado no se muestra ni se revierte. Cada reversión queda en el recorrido y en la auditoría.

**Limitaciones.** No se probó en el navegador ni con concurrencia.

**Estado.** Probado con 152 casos contra la base de datos.
