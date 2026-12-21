---
title: "Firma externa más segura y avisos al creador"
tags:
  - sistema-gestion-documental
  - firma
  - seguridad
---

# Firma externa más segura y avisos al creador

## Resumen
El enlace de firma externa limita las visitas, los rechazos y los reenvíos, se invalida tras 5 firmas fallidas y avisa al creador del flujo cuando caduca o se invalida.

## Descripción
La página del firmante admite hasta 30 visitas y 5 rechazos por enlace cada 15 minutos; a la quinta firma fallida el enlace deja de servir y el creador recibe un aviso en su bandeja y por correo (caso nuevo `documental_firma_externa_aviso`, sin el enlace). Cuando un enlace vence, el firmante pasa a «Expirado», el creador recibe el aviso y puede generar un enlace nuevo, limitado a 3 reenvíos por firmante y 20 por usuario por hora. El envío en físico avisa por correo a Para y Con copia después de confirmarse, el aviso rechaza enlaces que no sean http(s) y las claves de prueba de la PoC de firma se excluyen del control de versiones y del despliegue. Requiere reinstalar `firmaElectronica` (`InstallModule`, idempotente) para añadir la columna `FallosFirma`. Detalle: `docs/history/2026-12-11_sgd-task-096-endurecimiento-firma-externa--developer.md`.
