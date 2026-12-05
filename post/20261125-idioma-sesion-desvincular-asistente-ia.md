---
title: "Filtro de idioma, acceso a la sesión del Transcriptor y quitar vínculos en Actas"
tags:
  - asistenteIA
  - asistente_ia_v2
  - fase-2
---

# Filtro de idioma, acceso a la sesión del Transcriptor y quitar vínculos en Actas

## Resumen

El listado del Transcriptor filtra bien por idioma y permite abrir la sesión desde cada fila; las actas pueden dejar de estar ligadas a una conversación o transcripción.

## Descripción

### Contexto

Eran tres carencias detectadas al verificar la Fase 2: el filtro de idioma del Transcriptor daba error, las filas no llevaban acceso a la sesión y un vínculo de un acta no se podía quitar.

### Porqué

Hacer usables esos tres flujos sin cambiar el resto del comportamiento.

### Detalle

- Transcriptor: buscar por idioma (por ejemplo «es») funciona y se combina con el título. Cada fila del dueño, con permiso de edición, muestra el botón «Sesión»; el nivel más alto no lo ve en filas ajenas.
- Actas: nuevo botón «Quitar vínculo» en la edición, visible solo si el acta tiene ese vínculo, que pide confirmación, deja el campo vacío y recarga el formulario. El acta no se borra.
- La ruta nueva se activa al ejecutar «Actualizar Modulo» (el módulo pasa a 66 rutas).
- Verificado con pruebas sin base de datos; falta probar con la base real y en el navegador.
- Pendiente: el filtro de idioma del Traductor tenía el mismo error; corregido en 20261125-filtro-idiomas-traductor-conversaciones.md.
