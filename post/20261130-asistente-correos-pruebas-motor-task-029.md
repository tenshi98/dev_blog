---
title: El motor del Asistente Correos ya tiene sus pruebas automáticas
tags:
  - Asistente Correos
  - Pruebas
  - Seguridad
---

# El motor del Asistente Correos ya tiene sus pruebas automáticas

## Resumen

Las pruebas del motor que lee y clasifica los correos se trajeron al sistema de pruebas propio de la plataforma: 888 comprobaciones en 5 suites, todas en verde. Incluyen correos hostiles que intentan engañar a la inteligencia artificial.

## Descripción

### Contexto

El motor del Asistente Correos venía de otro sistema con sus propias pruebas, escritas para una herramienta que esta plataforma no usa. Sin ellas no había forma de saber si una modificación rompía la lectura, la decisión o los envíos.

### Porqué

Conservar la cobertura que ya existía y comprobar, además, que un correo malicioso no puede hacer que el asistente envíe información a un tercero, ejecute consultas peligrosas o dé por resueltas cosas que debe decidir una persona.

### Descripción

Se crearon cinco suites en el módulo: lectura del correo, decisión, salida (avisos, dudas y plantillas), conexiones con el sistema externo y seguridad (enlaces firmados y cifrado). Se cubren las 22 pruebas del origen que siguen vigentes. Ninguna usa internet ni envía correos reales. Para los correos hostiles se simula una IA que obedece al correo: aun así, el motor solo produce datos validados, no envía nada fuera de los destinatarios configurados, no ejecuta SQL ajeno y deja las decisiones dudosas en manos de una persona.

## Contenido del cambio

- 24 pruebas y 888 comprobaciones, todas correctas en la última ejecución.
- Casos de correo hostil: instrucciones al modelo, JSON mal formado, acciones y lugares inventados, SQL en el texto del correo.
- Protección contra conexiones a redes internas comprobada en los cuatro puntos donde el motor se conecta.

## Notas

Sin cambios de comportamiento ni acción requerida. Falta ejecutarlas también desde la pantalla de pruebas de la plataforma (requiere sesión de superadministrador).
