---
title: "Gestión Documental: bandejas de documentos"
tags:
  - Gestión Documental
  - Bandejas
---

# Gestión Documental: bandejas de documentos

## Descripción

Nuevo helper `FunctionsDocumentalBandejas`, que maneja las seis bandejas de cada usuario: Recibidos, Enviados, Reasignados, Archivados, En elaboración e Informados.

**Qué hace.** Coloca un documento en una bandeja sin duplicarlo aunque se pida dos veces, lo mueve de una bandeja a otra (por ejemplo archivar y desarchivar, que lo devuelve a Recibidos), calcula qué bandejas ajenas se ven por compartición (solo Recibidos y En elaboración), lista los documentos por bloques con buscador y filtros por fecha, categoría y remitente, con el semáforo de vencimiento, y cuenta cuántos hay, cuántos no se han leído, cuántos son urgentes y cuántos están vencidos.

**Estado.** Probado con 223 casos contra la base de datos. De las bandejas compartidas no se muestran los documentos confidenciales.
