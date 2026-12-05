---
title: "Editar un análisis reinicia su resultado; modo y modelo local van juntos"
tags:
  - asistenteIA
  - asistente_ia_v2
---

# Editar un análisis reinicia su resultado; modo y modelo local van juntos

## Descripción

### Contexto

Al editar un análisis de texto el resultado anterior se conservaba aunque cambiara la tarea o el texto. Y las opciones de modo y modelo local del asistente podían guardarse por separado.

### Detalle

Si se cambia la tarea o el texto, el análisis vuelve a «sin analizar» (resultado vacío y modelo «-»); si solo se cambia el título, el resultado se conserva. En las opciones del sistema, el modo y el modelo local deben enviarse juntos: con uno solo se rechaza con un mensaje que indica cuál falta. Si no se envía ninguno, el guardado funciona como antes.
