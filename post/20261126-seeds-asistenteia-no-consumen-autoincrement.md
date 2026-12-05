---
title: "Actualizar Módulo ya no infla los ids de asistenteIA"
tags:
  - asistenteIA
  - installer
  - fix
---

# Actualizar Módulo ya no infla los ids de asistenteIA

## Resumen
Al pulsar "Actualizar Módulo", las tablas de skills y modelos del asistente IA subían su contador de ids sin insertar filas. Las semillas ahora solo insertan lo que falta.

## Descripción

### Contexto
La actualización re-ejecuta las semillas del módulo `asistenteIA` con `INSERT IGNORE` sin clave primaria explícita.

### Porqué
InnoDB reserva un id por cada fila intentada aunque se descarte por duplicada.

### Descripción
`seedCatalogs()` usa ahora `INSERT ... SELECT ... WHERE NOT EXISTS` por `Clave` y por `(idModelo, Ruta)`. No pisa ediciones del usuario. Regla añadida a `docs/architecture/transactions/installer/seeds.md`.

## Contenido del cambio
Los ids dejan de crecer en cada actualización. Los ya consumidos no se recuperan solos.

## Notas
Sin breaking changes ni acción requerida.
