---
title: "Gestión Documental: acciones sobre el documento"
tags:
  - Gestión Documental
  - Documentos
---

# Gestión Documental: acciones sobre el documento

## Descripción

Se agregan las **acciones** que permiten mover un documento una vez redactado: enviar, reasignar, informar, archivar, desarchivar, abrir, devolver, responder y reasignar en masa.

**Enviar.** Revisa que el documento tenga asunto, texto, al menos un destinatario en Para, destinatarios permitidos por la política del área y adjuntos dentro de los límites. Luego le asigna su número (según el formato del tipo), lo pasa a Enviado, lo deja en Enviados de cada remitente y en Recibidos de cada destinatario y de las copias, y anota el envío en el recorrido. Si el tipo exige firma y el documento aún no está firmado, el envío se rechaza.

**Reasignar y devolver.** Quien tiene un documento en elaboración puede reasignarlo a otro usuario con un comentario; el destino pasa a ser el responsable y la copia del origen queda en Sumillados. Un documento recibido también se reasigna: el destino lo recibe y el origen lo conserva en Sumillados. El destinatario de una reasignación en elaboración puede devolverlo a quien se lo reasignó.

**Informar.** Pone el documento en Informados de otros usuarios, sin responsabilidad (no firman ni responden). Quien ya lo recibe se omite.

**Archivar y desarchivar.** Mueven el documento entre Recibidos y Archivados solo para el usuario que lo hace.

**Abrir.** Marca el documento como leído la primera vez que el usuario lo abre y deja un único registro de apertura en el recorrido.

**Responder.** Crea un borrador de respuesta con asunto «RE: …», con los remitentes del original como destinatarios y un texto inicial que cita el original; el documento original pasa a Respondido.

**Reasignación masiva.** Para cuando un funcionario deja de estar activo: pasa a otro usuario sus pendientes de Recibidos y En elaboración, hasta 200 por vez, e indica cuántos quedan.

**Cambio de comportamiento a tener en cuenta.** Cada acción queda en el recorrido del documento y en la auditoría. Los errores de la base de datos no se muestran al usuario.

**Limitaciones.** Todavía no se envían avisos por correo ni se actualiza el índice de búsqueda al enviar o informar; se conectarán en tareas posteriores. No se probó en el navegador.

**Estado.** Probado con 303 casos contra la base de datos.
