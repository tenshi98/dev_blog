---
title: "Purga periódica de reglas de firewall caducadas"
tags:
  - seguridad
  - cron
  - core
---

# Purga periódica de reglas de firewall caducadas

## Resumen

Un nuevo cron del núcleo retira de iptables las reglas de la lista negra cuyo bloqueo temporal ya venció.

## Descripción

### Contexto

Los bloqueos temporales de la lista negra caducan solos, pero la regla vencida seguía en iptables, inactiva, hasta el siguiente bloqueo o desbloqueo de esa IP.

### Porqué

Mantener limpio el firewall sin intervención manual.

### Descripción

Nuevo cron `Purgar reglas caducadas del firewall` (módulo `sistema`, cada 15 minutos) que borra solo las reglas DROP de INPUT con caducidad vencida; no toca reglas permanentes ni de otras cadenas, y si no hay permisos o iptables no falla: termina como omitido. Como todo cron nuevo nace inactivo: hay que sincronizar y activarlo desde el módulo de crones, y el usuario del crontab necesita los mismos privilegios sobre iptables que el bloqueo. Suite del core ampliada a 47 pruebas en verde (iptables real no verificado).

Detalle técnico: `docs/history/2026-12-03_purga-reglas-firewall-caducadas--developer.md`.
