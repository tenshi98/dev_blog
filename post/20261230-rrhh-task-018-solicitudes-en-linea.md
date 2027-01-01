---
title: "Recursos Humanos: solicitudes en línea"
tags:
  - recursos-humanos
  - portal
  - solicitudes
---

# Recursos Humanos: solicitudes en línea

## Resumen

El trabajador pide desde el portal un préstamo, una bonificación o un cambio de teléfono o dirección, y Recursos Humanos lo resuelve en el backoffice. Lo enviado viaja sellado: el portal no puede volver a leerlo.

## Qué puede hacer el trabajador

- Enviar la solicitud con hasta 5 adjuntos (PDF, JPG o PNG, 10 MB cada uno).
- Ver su estado y las respuestas.
- Agregar antecedentes cuando la solicitud queda «Con observaciones».

## Qué puede hacer Recursos Humanos

En Recursos Humanos → Solicitudes:

- Aceptar, corrigiendo antes los datos si hace falta. Un préstamo queda «Solicitado» y quien lo aceptó puede aprobarlo; una bonificación queda «Pendiente», con las mismas reglas del alta manual; un cambio de datos actualiza solo teléfono y dirección.
- Rechazar o pedir antecedentes, con un motivo que el trabajador ve. Una solicitud «Con observaciones» también se puede rechazar.

El trabajador recibe un correo que avisa que hay respuesta, sin montos ni motivos. Para que incluya el enlace hay que definir `PORTAL_TRABAJADORES_URL` en la configuración del backoffice.

## Corrección incluida

Las pantallas del portal entregadas en TASK-017 mostraban mal los textos con comillas o apóstrofos (doble escape). Quedó corregido.

## Pendiente

- Probar en navegador las pantallas con sesión iniciada.
- El egreso todavía no rechaza las solicitudes abiertas (TASK-021).
