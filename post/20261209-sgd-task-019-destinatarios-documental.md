---
title: "Gestión Documental: destinatarios de los documentos"
tags:
  - Gestión Documental
  - Destinatarios
  - Listas de distribución
---

# Gestión Documental: destinatarios de los documentos

## Descripción

Nuevo helper `FunctionsDocumentalDestinatarios`, el resolutor único de quién recibe un documento.

**Contexto.** Al enviar un documento hay que saber exactamente quiénes son el remitente, los destinatarios (Para) y los que reciben copia, sin repetir personas y respetando la política de remisión de cada área y quién puede usar cada lista de distribución.

**Qué hace.** Convierte lo que se elige en el autocomplete (usuarios y listas) en una lista de personas: expande las listas, comprueba que el remitente pueda usarlas y pueda escribir a cada persona, quita repetidos (quien aparece directo y por una lista queda una sola vez; quien está en Para no se repite en Con copia) y guarda de qué lista viene cada persona. Después valida que haya al menos un destinatario en Para y que el tipo de documento admita el número de remitentes elegido.

**Estado.** Probado con 119 casos contra la base de datos, incluyendo listas restringidas, política de remisión y duplicados.
