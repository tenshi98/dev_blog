---
title: "Topes de audio por modo, exportación con traducción y nombre real del audio"
tags:
  - asistenteIA
  - asistente_ia_v2
  - fase-2
---

# Topes de audio por modo, exportación con traducción y nombre real del audio

## Resumen

El Transcriptor admite audios de hasta 200 MB, los audios Ogg, M4A y WebM de más de 30 minutos se rechazan con un aviso claro, el Traductor exporta también la traducción y el Transcriptor guarda el nombre real del audio.

## Descripción

### Contexto

Tras revisar las pantallas de transcripción y traducción, se decidió ajustar los límites de audio, enriquecer la exportación del Traductor y dejar de mostrar «-» como nombre de las transcripciones.

### Porqué

Los audios largos de reuniones suelen pesar más de 100 MB en WAV, pero solo el Transcriptor los procesa por trozos; los formatos Ogg, M4A y WebM no se pueden leer por trozos en el navegador; y quien exporta una conversación traducida espera obtener también la traducción.

### Detalle

- Tope de tamaño: 100 MB en Conversaciones y Traductor, 200 MB en el Transcriptor. El mensaje indica el tope que se aplicó.
- Los audios Ogg, M4A y WebM de más de 30 minutos no se admiten: el aviso sugiere convertirlos a WAV o MP3 o dividirlos. Hasta 30 minutos se transcriben igual que antes.
- Exportar del Traductor incluye la traducción: en TXT bajo cada intervención con `    > `, y en SRT/VTT como segunda línea del mismo subtítulo. Los turnos sin traducción salen como siempre.
- Al guardar una transcripción se registra el nombre del archivo elegido (sin ruta), también al usar «Guardar lo transcrito» tras cancelar.
