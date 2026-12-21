---
title: "Patrón único de escape de salida en las vistas y método para clasificarlas"
tags:
  - frontend
  - docs
  - seguridad
---

# Patrón único de escape de salida en las vistas y método para clasificarlas

## Resumen
Queda documentado cuándo y cómo escapar un dato en una vista para no escapar dos veces ni abrir un XSS.

## Descripción

### Contexto
Fat-Free ya escapa todo lo que llega a la vista y muchas vistas lo volvían a escapar, con textos como `&lt;b&gt;` visibles. Se iba a corregir un barrido de cientos de vistas sin un criterio común.

### Porqué
Había dudas sobre si `double_encode=false` perdía datos y qué hacer en atributos, `onclick`, JSON y HTML con formato.

### Descripción
Con pruebas de renderizado real se comprobó que `htmlspecialchars(..., ENT_QUOTES, 'UTF-8', false)` no pierde fidelidad ni abre XSS con datos que vienen de Fat-Free, y que sí pierde con datos ya decodificados en la vista. La nueva página `docs/architecture/ui/output-escaping.md` trae la tabla de decisión por caso (texto, atributo, `onclick`, JSON, HTML saneado, campos de formulario) y los contraejemplos probados. También se midió cuántas vistas necesitan el arreglo y se detectó que los campos de `Fnc_FormInputs` duplican el escape en los formularios de edición.

## Contenido del cambio
Documentación: nueva página de escape de salida, enlace desde la skill de frontend, mapa de arquitectura y nota en la guía de datos sensibles. No hay cambios de código.

## Notas
Falta el ADR que lo convierta en norma (lo redacta el Architect) y decidir cómo corregir `Fnc_FormInputs`. Ver el registro técnico `2026-12-10_patron-escape-salida-vistas--debugger.md`.
