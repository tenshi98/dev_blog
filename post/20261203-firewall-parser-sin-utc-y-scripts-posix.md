---
title: "Firewall: purga compatible con iptables real y confirmación del bloqueo"
tags:
  - seguridad
  - core
---

# Firewall: purga compatible con iptables real y confirmación del bloqueo

## Resumen

La purga de reglas caducadas ahora reconoce el formato real de iptables, y el bloqueo de IP confirma que se aplicó.

## Descripción

### Contexto

iptables 1.8 no muestra `--utc` al listar, por lo que la purga no habría retirado ninguna regla; además un script usaba sintaxis exclusiva de bash y el bloqueo podía informar error aunque se aplicara.

### Porqué

Correcciones de la revisión del cambio de endurecimiento.

### Descripción

La purga ya no exige `--utc` (descarta las reglas con hora local o del kernel), el script de persistencia es compatible con `sh`, y el bloqueo/desbloqueo termina con una confirmación `OK` que `tareasServer` verifica. Pruebas del core ampliadas a 57 en verde; comprobado el formato en un iptables aislado, sin tocar el firewall del host.

Detalle técnico: `docs/history/2026-12-03_firewall-parser-sin-utc-y-scripts-posix--developer.md`.
