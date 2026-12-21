---
title: "Plan de endurecimiento de la firma externa del sistema documental"
tags:
  - sistema-gestion-documental
  - firma
  - seguridad
  - planificacion
---

# Plan de endurecimiento de la firma externa del sistema documental

## Resumen
Queda planificado cerrar los menores de la revisión de la Fase 2: más protección del enlace de firma externa, avisos al creador y limpieza de las claves de prueba.

## Descripción
Se planifica limitar el reenvío de enlaces de firma y las visitas y rechazos por enlace, invalidar el enlace tras 5 firmas fallidas y avisar al creador del flujo (bandeja, recorrido y correo). El cron marcará como expirado al firmante cuyo enlace caduca y avisará al creador, que podrá generar un enlace nuevo. El aviso de firma externa validará que la URL sea http(s), el envío en físico avisará por correo a los destinatarios y las claves de prueba de la PoC quedarán fuera del repositorio y del despliegue.

## Impacto
Solo documentación del proyecto: sin cambios de código ni de base de datos hasta que se implemente.
