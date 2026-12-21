---
title: "Gestión Documental: acceso y confidencialidad de documentos"
tags:
  - Gestión Documental
  - Acceso
---

# Gestión Documental: acceso y confidencialidad de documentos

## Descripción

Nuevo helper `FunctionsDocumentalAcceso`, que decide quién puede ver y quién puede editar un documento.

**Qué hace.** Indica qué papel tiene un usuario en un documento (creador, responsable, remitente, destinatario, informado, bandeja compartida, jefe de área o autorizado expreso). Un documento confidencial solo lo ven su creador, quienes lo envían o reciben y quienes ya lo tienen en una bandeja; el jefe de área no. Mientras un documento no se ha enviado, sus destinatarios todavía no lo ven. Solo se edita un documento en elaboración, por su responsable o por quien tenga compartida la bandeja En elaboración. También arma la restricción de la búsqueda de documentos, personal o global.

**Estado.** Probado con 170 casos contra la base de datos.
