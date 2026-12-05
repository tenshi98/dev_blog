---
title: Validaciones más sólidas con F3 Audit
tags:
  - F3
  - Seguridad
  - Validaciones
---

# Validaciones más sólidas con F3 Audit

## Resumen

La validación de correos y URLs y la detección de bots y móviles se apoyan ahora en el componente Audit de Fat-Free. Las URL con esquemas peligrosos como `javascript://` se rechazan.

## Descripción

### Contexto

Estas comprobaciones eran código propio y Audit no se usaba.

### Porqué

Reutilizar lo que el framework ya ofrece y endurecer la validación de URLs.

### Descripción

Se integró Audit en `FunctionsDataValidations` y `FunctionsServerClient`, conservando las listas propias de dispositivos y bots como complemento.

## Contenido del cambio

Correos sin consulta DNS, URLs más estrictas y mejor detección de bots, sin perder cobertura de móviles.

## Notas

Sin breaking changes ni acción requerida.
