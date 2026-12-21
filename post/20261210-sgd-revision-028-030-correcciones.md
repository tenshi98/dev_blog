---
title: "Gestión Documental: correcciones de adjuntos y versiones"
tags:
  - Gestión Documental
  - Documentos
---

# Gestión Documental: correcciones de adjuntos y versiones

## Descripción

Tras una revisión independiente se corrigen varios detalles de adjuntos y versiones.

**Doble clic.** Revertir una versión, eliminar un adjunto y reemplazarlo ya no se pueden enviar dos veces por un doble clic: mientras una operación está en curso, el reenvío se ignora. Antes un doble clic en Revertir creaba dos versiones.

**Archivos cifrados.** Si falla algo justo después de cargar un adjunto y la operación se deshace, el archivo cifrado que se había guardado se borra también.

**Versión con cuerpo dañado.** Al abrir una versión cuyo archivo está alterado o ausente, el aviso ahora dice «No se pudo recuperar el cuerpo de esta versión» en lugar de decir que no tiene cuerpo.

**Lista de versiones.** Solo muestra versiones cuyo archivo pertenece al mismo documento.

**Seguridad de acceso.** Las carpetas del módulo quedan bloqueadas para acceso directo desde la web.

**Sin cambios.** Los PDF se siguen mostrando en el navegador con las mismas cabeceras de seguridad: se comprobó que el visor funciona.

**Limitaciones.** No se probó en el navegador el doble clic ni otros navegadores además de Chromium.

**Estado.** Probado con 507 casos entre las tres suites afectadas.
