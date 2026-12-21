---
title: "Gestión Documental: redacción de documentos"
tags:
  - Gestión Documental
  - Documentos
---

# Gestión Documental: redacción de documentos

## Descripción

Nueva pantalla de **Documentos** en el backoffice para redactar documentos en borrador antes de enviarlos.

**Qué hace.** Muestra un listado con filtros por asunto, número, tipo, área, categoría y estado, con lo que cada usuario puede ver. Desde el botón de redactar se crea un borrador indicando el tipo documental, el área de origen, el asunto, un resumen opcional, la categoría (normal, confidencial o urgente), una fecha de vencimiento opcional, los destinatarios (de, para y con copia) y el texto, escrito con un editor con formato. Se puede cargar una plantilla en el editor. Al crearlo se abre la ficha del documento, que tiene una pestaña de resumen y otra para editar los datos.

**Destinatarios.** Se buscan escribiendo al menos 2 letras; solo aparecen los usuarios y listas a los que el usuario puede remitir según su área. Para guardar un borrador no hace falta indicar el destinatario; se exige al enviar.

**Reglas.** Cada vez que se guarda el documento se crea una versión nueva; no hay guardado automático. El texto se limpia antes de guardarse (se quitan scripts, formularios y enlaces peligrosos) y se guarda cifrado. Solo el responsable del documento puede editarlo mientras está en elaboración, y quien no tiene acceso a un documento ve el mismo aviso que si no existiera. Un borrador puede eliminarlo solo su creador; un documento ya enviado no se puede eliminar. El número del documento no se asigna aquí, sino al enviarlo.

**Cambio de comportamiento a confirmar.** Eliminar un borrador no borra la fila: queda anulado y oculto, porque su recorrido de acciones debe conservarse.

**Limitaciones.** Las pestañas de adjuntos, versiones y recorrido aparecerán cuando se creen sus pantallas. No se probó en el navegador: el editor, el buscador de destinatarios y las ventanas emergentes se verificaron solo por el código que generan.

**Estado.** Probado con 770 casos contra la base de datos.
