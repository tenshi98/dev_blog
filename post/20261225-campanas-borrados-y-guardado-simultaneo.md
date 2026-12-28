---
title: "Borrados de campañas y guardado simultáneo"
tags:
  - campanas
  - facturacion
---

# Borrados de campañas y guardado simultáneo

## Resumen

Los borrados de campañas funcionan y respetan las demás campañas; dos usuarios pueden guardar pagos u opciones a la vez.

## Descripción

### Contexto

Borrar una pérdida o quitar un producto de una partida daba error. El borrado masivo afectaba a otras campañas. Al guardar a la vez aparecían errores o partidas repetidas.

### Porqué

Para proteger los datos y evitar reintentos.

### Descripción

- El borrado masivo se limita a la campaña elegida.
- No se crean partidas repetidas.
- Un pago simultáneo se guarda, salvo que supere el total del documento.
- La instalación de facturación no falla si ya hay documentos repetidos.

## Contenido del cambio

Correcciones en campañas, facturación y opciones de plataforma.

## Notas

Conviene revisar si algún borrado masivo anterior eliminó partidas de otra campaña.
