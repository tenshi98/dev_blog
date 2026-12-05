---
title: "Filtro de idiomas corregido en Traductor y Conversaciones"
tags:
  - asistenteIA
  - asistente_ia_v2
  - fase-2
---

# Filtro de idiomas corregido en Traductor y Conversaciones

## Resumen

Buscar por idioma en los listados de Traductor y Conversaciones ya no da error.

## Descripción

### Contexto

El buscador trataba IdiomaA e IdiomaB como números y rechazaba cualquier código como «es».

### Porqué

Hacer usable el filtro de idioma, igual que ya se hizo en el Transcriptor.

### Detalle

- Buscar por idioma (por ejemplo «es») funciona y se combina con el título; la coincidencia es parcial.
- Verificado con pruebas sin base de datos; falta probar con la base real y en el navegador.
