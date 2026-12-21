---
title: "Gestión Documental: adjuntos de documentos"
tags:
  - Gestión Documental
  - Adjuntos
---

# Gestión Documental: adjuntos de documentos

## Descripción

Nuevo helper `FunctionsDocumentalAdjuntos`, que valida, guarda y elimina los archivos adjuntos de un documento.

**Qué hace.** Comprueba que el archivo no pase el tamaño máximo, que la suma de adjuntos del documento no supere el total configurado, que la extensión esté permitida y no sea ejecutable, y que el contenido real corresponda a esa extensión. Guarda el archivo cifrado, con su huella y su clave protegida, y deja anotado en el recorrido y en la auditoría quién lo agregó o eliminó. Un adjunto agregado cuando el documento ya está firmado se marca como posterior a la firma y no se puede eliminar. Eliminar solo es posible mientras el documento está en elaboración, y es una baja lógica.

**Estado.** Probado con 147 casos contra la base de datos.
