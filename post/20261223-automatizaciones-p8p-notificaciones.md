---
title: "Notificaciones en el admin: campana y «Mis notificaciones»"
tags:
  - sdd
  - automatizaciones
  - notificaciones
---

# Notificaciones en el admin: campana y «Mis notificaciones»

## Resumen
El admin tiene una campana con el número de avisos sin leer y una pantalla «Mis notificaciones». Cualquier módulo puede crear avisos.

## Descripción

### Contexto
Parte del proyecto Automatizaciones (`projects/automatizaciones-p8p/`, TASK-021).

### Porqué
Los flujos automáticos necesitan avisar a las personas dentro del sistema, no solo por correo.

### Descripción
- Campana en la cabecera con los 8 avisos sin leer más recientes.
- Pantalla con filtro por estado, detalle y «Marcar todas como leídas».
- Cada usuario solo ve los suyos.
- Purga diaria (se activa desde el módulo de crons): leídas de más de 90 días y no leídas de más de 365.
- Nueva pantalla de variables globales para los workflows: las secretas se guardan cifradas y no se vuelven a mostrar (TASK-011).
- Nuevas tareas programadas de Automatizaciones: ejecución de la cola cada minuto y purga diaria. Nacen inactivas: hay que pulsar «Sincronizar» en Crones y activarlas (TASK-016).
- Ya funcionan las direcciones públicas de Automatizaciones: webhooks, receptores de disparadores, chat y el retorno de la conexión OAuth2 (TASK-017). Cada dirección IP sigue limitada a 20 peticiones por minuto por el límite general de la plataforma.
- La pantalla principal suma cuatro cuadros de Automatizaciones (ejecuciones de 24 horas, cola, workflows activos y últimos fallos) para quien tenga el permiso de Ejecuciones (TASK-018).
- Tres pasos nuevos para los workflows: «Consultar datos» (solo lectura, sin tablas ni columnas sensibles), «Enviar correo» y «Crear notificación». Hay que pulsar «Sincronizar» en la pantalla Nodos y activarlos (TASK-008).
- Manual del módulo Automatizaciones (instalación, permisos, webhooks, crons, límites y avisos) y de las notificaciones (TASK-019).
- En instalaciones existentes hay que reinstalar el módulo Sistema para crear la tabla.
- Revisión general de Automatizaciones: todas las pruebas del proyecto en verde. Queda un defecto menor abierto (cancelar una ejecución justo cuando el worker la toma puede dar un error genérico) y las pantallas sin verificar en navegador (TASK-020).
