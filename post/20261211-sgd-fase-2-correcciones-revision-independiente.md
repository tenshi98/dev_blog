---
title: "Correcciones de seguridad en la firma electrónica"
tags:
  - sistema-gestion-documental
  - firma
  - seguridad
---

# Correcciones de seguridad en la firma electrónica

## Resumen
Se cerró un acceso indebido al detalle de flujos de firma ajenos y se escapó la salida de los certificados para evitar inyección de scripts.

## Descripción

### Contexto
Una revisión independiente encontró que con el identificador de un flujo de otro usuario se veían los firmantes, y que los datos de los certificados se mostraban sin escapar.

### Porqué
Proteger la información de terceros y evitar scripts maliciosos en nombres de certificados.

### Descripción
El detalle de un flujo o certificado ajeno responde ahora «no encontrado»; las vistas escapan todo texto y los botones ya no incrustan el nombre en el código. Se añadieron pruebas y se comprobaron con mutaciones.

## Contenido del cambio
Los usuarios solo ven sus propios flujos y certificados, y los nombres con caracteres especiales se muestran de forma inofensiva.
