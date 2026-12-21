---
title: "ADR-0042: nota de estado sobre la corrección central de los formularios"
tags:
  - docs
  - frontend
---

# ADR-0042: nota de estado sobre la corrección central de los formularios

## Descripción

### Contexto
El ADR-0042 seguía diciendo que la corrección de los campos de formulario estaba «en implementación», cuando las plantillas ya se habían corregido.

### Porqué
Los ADR aceptados no se reescriben, así que el cambio de estado se anota al final, como las enmiendas.

### Detalle
Se añadió al ADR una nota de estado fechada el 2026-12-10: las 50 plantillas de `Forms/` escapan `Value` y `Placeholder` sin doble codificación y las 5 vistas de correos pasan el valor tal cual. La ampliación a la clase `UIFormInputs` consta como en curso. La decisión y su estado no cambian. Registro técnico: `docs/history/2026-12-10_nota-estado-adr-0042-forms-central--architect.md`.
