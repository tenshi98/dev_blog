---
title: "Pruebas más rápidas: piloto con PHPUnit"
tags:
  - pruebas
  - bodegas
  - maquinas
---

# Pruebas más rápidas: piloto con PHPUnit

## Resumen

Todas las pruebas de la plataforma se ejecutan ahora con un solo comando, en paralelo y sobre una copia temporal de la base de datos. Las de Bodegas se reescribieron en un formato mucho más corto y se crearon las tres que faltaban en Máquinas. No cambia ninguna pantalla.

## Detalle

- Las pruebas nuevas usan la aplicación de verdad: crean, editan y borran registros en la copia, en lugar de revisar el texto del código.
- Diecisiete reglas comunes revisan de una vez los 34 módulos.
- La revisión encontró 16 defectos que siguen sin corregir. Los más importantes afectan al stock de bodegas al borrar movimientos y a la edición de zonas y racks.

## Pendiente

Decidir si se convierte el resto de los módulos y en qué orden se corrigen los defectos.
