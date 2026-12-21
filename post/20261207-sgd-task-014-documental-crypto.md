---
title: "Gestión Documental: cifrado de archivos en reposo"
tags:
  - Gestión Documental
  - Seguridad
  - Cifrado
---

# Gestión Documental: cifrado de archivos en reposo

## Resumen
Nuevo helper `FunctionsDocumentalCrypto` que cifra y descifra los archivos del módulo documental con `sodium`, y su suite de pruebas.

## Descripción

### Contexto
Los documentos no pueden guardarse en claro ni abrirse fuera del sistema. El módulo `documental` necesita una pieza común, usable también por cron y por la firma externa, que guarde cada archivo cifrado y lo devuelva solo a quien lo pide a través del sistema.

### Porqué
Cumple el requisito de documentos cifrados en reposo (RF-098, ADR-0037) sin modificar el gestor de archivos existente y sin cargar archivos enteros en memoria.

### Detalle
Cada archivo se cifra por bloques de 64 KiB con una clave propia, que a su vez se protege con una clave derivada de la clave maestra del sistema. Un archivo alterado, truncado, con bloques cambiados de orden o sin su marca final se rechaza con un error; ni las claves ni las rutas aparecen en los mensajes. Los archivos se guardan en `admin/app/modules/documental/storage/AAAA/MM/` con nombre aleatorio, fuera del acceso web (se comprobó que responde 403). La suite propia (261 casos, incluidos casos adversariales y mutaciones deliberadas) pasa por CLI.
