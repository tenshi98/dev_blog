---
title: "Gestión Documental: ver y descargar archivos"
tags:
  - Gestión Documental
  - Documentos
---

# Gestión Documental: ver y descargar archivos

## Descripción

Se agrega la lectura de los archivos de un documento (adjuntos, PDF y anexos): **Ver** lo muestra en el navegador y **Descargar** lo baja. Con esto funcionan los botones de la pestaña Adjuntos.

**Quién puede leer.** Solo quien puede ver el documento. Si el archivo no existe, fue eliminado o el usuario no tiene acceso, la respuesta es siempre la misma («Registro inexistente»), para no revelar que el archivo existe.

**Qué se muestra.** Ver abre en el navegador los PDF, las imágenes y el texto plano; cualquier otro tipo se descarga. El texto del documento (el cuerpo) no se entrega por esta vía. Los adjuntos eliminados tampoco.

**Seguridad.** Los archivos están cifrados en disco y se descifran solo al entregarlos. Antes de enviar se comprueba que el contenido no haya sido alterado; si lo fue, no se entrega nada y se muestra un error genérico. El nombre del archivo lo fija el servidor y el navegador no guarda copia en caché.

**Cambio de comportamiento a tener en cuenta.** Cada lectura queda en la auditoría (usuario, archivo y si fue ver o descargar). Si la auditoría no puede escribirse, el archivo no se entrega.

**Limitaciones.** No se probó en el navegador ni con la entrega HTTP real; no se probaron archivos de varios MB.

**Estado.** Probado con 117 casos contra la base de datos.
