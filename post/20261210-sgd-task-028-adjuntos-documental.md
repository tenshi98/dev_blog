---
title: "Gestión Documental: adjuntos del documento"
tags:
  - Gestión Documental
  - Documentos
---

# Gestión Documental: adjuntos del documento

## Descripción

Se agrega la pestaña **Adjuntos** de la ficha del documento: permite agregar, ver la lista, reemplazar y eliminar los archivos adjuntos de un documento.

**Agregar.** Se elige un archivo y se guarda cifrado. Se revisa el tamaño del archivo, el total del documento, la extensión permitida y que el contenido corresponda a su extensión; el formulario muestra los límites vigentes. En elaboración agrega quien puede editar el documento; con el documento en firma o firmado, solo su responsable. Si el documento ya está firmado, el adjunto queda marcado como **posterior a la firma**.

**Lista.** Muestra el nombre, el tamaño, quién lo cargó, la fecha y si es anterior o posterior a la firma. Los adjuntos eliminados no se muestran.

**Reemplazar y eliminar.** Solo con el documento en elaboración y por quien puede editarlo. Un adjunto posterior a la firma no se puede eliminar ni reemplazar. Al reemplazar, si el archivo nuevo no es válido el adjunto actual queda como estaba. La eliminación es lógica: el archivo cifrado se conserva.

**Cambio de comportamiento a tener en cuenta.** Cada alta y baja queda en el recorrido y en la auditoría. Un nombre de archivo con ruta se guarda solo con su nombre base. Los botones Ver y Descargar de la lista funcionarán cuando se haga la lectura de archivos cifrados.

**Limitaciones.** No se probó en el navegador ni con una subida real por la interfaz.

**Estado.** Probado con 198 casos contra la base de datos.
