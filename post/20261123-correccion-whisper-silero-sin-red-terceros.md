---
title: "Whisper y Silero del Asistente IA ya no se piden a terceros"
tags:
  - asistenteIA
  - asistente_ia_v2
  - fix
---

# Whisper y Silero del Asistente IA ya no se piden a terceros

## Descripción

### Contexto
La revisión detectó que elegir un Whisper no instalado lo descargaba de Hugging Face y que Silero se cargaba sin su configuración.

### Porqué
El asistente debe funcionar sin red a terceros.

### Detalle
- El selector de motor deshabilita los Whisper no instalados; si el elegido o ninguno está instalado, se muestra un error claro en vez de descargar.
- Silero se carga con la configuración que necesita su repositorio.
- El aviso de descarga muestra el tamaño real del motor elegido (tiny ~41 MB, base ~80/145 MB, small ~249 MB).
- El selector aparece aunque falte el campo del micrófono.
- Pendiente probar en navegador.
