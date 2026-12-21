---
title: "Gestión Documental: ajuste de rutas del instalador documental"
tags:
  - Gestión Documental
  - Installer
---

# Gestión Documental: ajuste de rutas del instalador documental

## Resumen
El instalador del módulo documental pasa de 104 a 75 rutas: se quitan las que ningún controlador usará y se añaden las que sí necesitan.

## Descripción

### Contexto
La primera versión seguía las hojas al pie de la letra y declaraba rutas estándar para todos los sub-recursos.

### Porqué
Evitar rutas sin controlador y dejar declaradas las acciones previstas (buscar destinatarios, aplicar plantilla, reemplazar adjunto, revertir versión, imprimir recorrido y contadores de bandejas).

### Detalle
Se quitaron 35 rutas y se añadieron 6; el envío físico se instalará con la ampliación de la Fase 2. Se verificó por CLI que instalar dos veces no duplica nada y que desinstalar deja la base como estaba.
