---
title: "Spec lista para integrar mapas y datos geográficos de Chile en el backoffice"
tags:
  - geografia
  - mapas
  - sdd
  - chile
---

# Spec lista para integrar mapas y datos geográficos de Chile en el backoffice

## Resumen

Se diseñó, sin programar, la integración de los mapas por región y comuna de Chile (datos de la Biblioteca del Congreso Nacional): mapas coloreados en widgets e informes, selector de comuna por clic en formularios y detección offline de la comuna de unas coordenadas. El proyecto `geografia-chile` queda con requisitos, especificaciones, arquitectura y 193 tareas atómicas a la espera de aprobación.

## Descripción

### Contexto

La carpeta `1INTEGRAR/` traía los límites de comunas y regiones de Chile y un conjunto de algoritmos de mapas. El backoffice solo tenía mapas por coordenadas y los catálogos de regiones y comunas no guardan el código oficial (CUT) que permite cruzarlos con esos límites.

### Porqué

Se quiere ver ventas, clientes y flota por región o comuna, elegir la ubicación de un registro con un clic y saber en qué comuna cae una coordenada sin pagar ni depender de un servicio externo, sin hacer más pesadas las pantallas que no usan mapas.

### Descripción

- Proyecto `projects/geografia-chile/` con requisitos (incluida la lista de ideas de una segunda fase, sin tareas todavía), cinco especificaciones, arquitectura, 193 tareas ejecutables y un esqueleto de validación con los cinco fallos más probables sin prueba.
- Dos decisiones de arquitectura propuestas: los recursos geográficos se descargan solo cuando una pantalla pide un mapa (nada en la cabecera global) y los cambios a los catálogos de ubicación viajan en un archivo de migración nuevo, aplicado de forma repetible por un módulo nuevo `geografia`, sin tocar el instalador inicial.
- Se midieron los datos reales: 351 comunas en el sistema frente a 345 en el mapa oficial, 15 regiones frente a 16 (falta Ñuble) y los casos que hay que conciliar a mano.

- Actualización del mismo día: los tres informes geográficos (catálogo, entidades por comuna y cobertura de flota) se agrupan en la categoría de permisos "Geografía Chile" bajo el módulo `geografia`; se descarta la exposición por MCP y se decide dotar de coordenadas a las máquinas (pendiente de planificar).

- Aprobación: el usuario aceptó la especificación completa con los valores propuestos; las decisiones de diseño quedan firmes y las dos decisiones de arquitectura pasan a aceptadas. Además se planificó (17 tareas) dotar a las máquinas de ubicación con un mapa editable en su ficha.

## Contenido del cambio

No hay cambios visibles todavía: es la especificación. Cuando se apruebe y se implemente, el administrador verá un nuevo catálogo geográfico, tres bloques con mapa en la pantalla principal, dos informes nuevos y un mapa en el informe de ventas, además de un selector de comuna en los formularios de contactos, usuarios y solicitantes.

## Notas

Sin breaking changes ni acción requerida. Ya no quedan preguntas abiertas: el usuario aceptó todos los valores propuestos.
