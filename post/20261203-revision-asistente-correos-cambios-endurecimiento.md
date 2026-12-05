---
title: "Revisión del asistente de correos y la lista negra tras el endurecimiento"
tags:
  - asistente-correos
  - revision
  - seguridad
---

# Revisión del asistente de correos y la lista negra tras el endurecimiento

## Resumen

Revisión de solo lectura de los cambios del 3 de diciembre. Las suites ejecutadas pasan, pero se detectó que la purga de reglas caducadas del firewall no reconoce las reglas reales de iptables 1.8.10.

## Descripción

### Contexto

Se revisó el módulo `asistenteCorreos` y el core tocado (shell del servidor, fuerza bruta, `queryNRows`, cron de purga).

### Porqué

Comprobar que el cambio de ruta del almacenamiento, el saneado de errores y la caducidad de la lista negra no introdujeron regresiones.

### Detalle

No se modificó código. Hallazgo clave: `iptables -S` no imprime `--utc` y el parser lo exige, por lo que `firewallPurgaCron` no purgaría nada. Las pruebas no lo detectaban porque usan salida fabricada.
