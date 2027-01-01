---
title: "Tres módulos más con las pruebas nuevas"
tags:
  - pruebas
  - calidad
---

# Tres módulos más con las pruebas nuevas

## Resumen

Gestión documental, el asistente de correos y las automatizaciones se comprueban ya con el nuevo sistema de pruebas. Revisar toda la plataforma lleva menos de tres minutos.

## Descripción

### Contexto

Bodegas fue el primer módulo en usar el nuevo sistema. Los tres siguientes eran los que más código de pruebas acumulaban.

### Porqué

Las pruebas anteriores eran lentas y a menudo solo leían el código, sin ejecutarlo.

### Descripción

- Las pruebas nuevas usan los tres módulos como lo haría una persona, sobre una copia temporal de los datos.
- Los correos y servicios externos se simulan: ninguna prueba nueva sale a Internet.
- La revisión final detectó trece pruebas del asistente de correos que se habían quedado sin convertir. Se recuperaron de la copia de seguridad.
- Aparecieron tres defectos menores, anotados para corregirlos.

## Contenido del cambio

Para el uso diario de la plataforma no cambia nada. El equipo técnico puede comprobar un cambio en menos de un minuto por módulo.

## Pendiente

Quedan 29 módulos con las pruebas anteriores, que siguen funcionando. Cada uno se convertirá cuando se trabaje en él.
