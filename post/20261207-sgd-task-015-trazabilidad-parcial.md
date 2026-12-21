---
title: "Gestión Documental: auditoría y contexto de trazabilidad"
tags:
  - Gestión Documental
  - Auditoría
  - Trazabilidad
---

# Gestión Documental: auditoría y contexto de trazabilidad

## Resumen
Primera parte del helper `FunctionsDocumentalTrazabilidad`: contexto del request, copia de nombre y cargo de quien actúa y registro de auditoría propia. El recorrido del documento queda para cuando exista la configuración del módulo.

## Descripción

### Contexto
El módulo documental necesita saber quién hizo qué, desde dónde y con qué cargo, y conservarlo aunque el usuario cambie después. Las tablas de auditoría y recorrido ya existían desde el instalador.

### Porqué
Cumple los requisitos de trazabilidad y auditoría (RF-060, RF-061, RF-062, RF-100, ADR-0038) con tablas propias, sin mezclar eventos de otros módulos.

### Detalle
Cada evento de auditoría guarda fecha, actor (con su nombre copiado), acción, entidad, resultado, IP, agente de usuario y los datos antes y después en JSON. La IP se toma solo de la conexión, nunca de cabeceras que el cliente pueda falsificar. Un evento que incluya claves como contraseña, clave, certificado o token se rechaza con un error, y los mensajes de error nunca muestran valores sensibles. Si la auditoría es obligatoria y no se puede escribir, se lanza un error para que quien la llamó revierta su transacción. Se verificó con 253 casos de prueba contra la base de datos real, sin tocar usuarios. El registro del recorrido del documento (`recorrer`) y el cierre de su suite quedan pendientes de la configuración del módulo.
