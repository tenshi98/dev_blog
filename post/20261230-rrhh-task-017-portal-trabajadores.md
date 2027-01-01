---
fecha: 2026-12-30
agente: developer
proyecto: recursos-humanos
tareas_relacionadas: projects/recursos-humanos/tasks/TASK-017.md
archivos_afectados:
  - vendors/application/functions_commons/FunctionsRrhhCuentas.php
  - sites_portal_trabajadores/
  - admin/app/modules/recursosHumanos/controller/rrhhTrabajadoresPortal.php
  - admin/app/modules/recursosHumanos/controller/rrhhTrabajadores.php
  - admin/app/modules/recursosHumanos/views/rrhhTrabajadores-Resumen.php
  - admin/app/modules/recursosHumanos/views/rrhhTrabajadores-Resumen-Portal-UpdateList.php
  - admin/app/modules/recursosHumanos/installer/files/portal_trabajadores_usuario.sql
  - admin/app/modules/recursosHumanos/testing/FunctionsRrhhCuentasTesting.php
  - admin/app/modules/recursosHumanos/testing/rrhhTrabajadoresPortalTesting.php
tipo_cambio: funcionalidad
sustituye_a: ninguno
amplia_a: ninguno
cambio_relacionado: docs/history/2026-12-30_rrhh-task-017-portal-trabajadores--developer.md
---

# Recursos Humanos: portal de trabajadores (sitio, cuentas y consulta)

## 1. Contexto / Estado previo

TASK-017 estaba pendiente. Las tablas `rrhh_portal_cuentas` y `rrhh_portal_codigos` y las rutas de habilitar y bloquear ya existían en el instalador, sin código detrás.

## 2. Porqué (motivación, problema, requisito)

RF-027, RF-028 y RT-005: el trabajador consulta sus datos, préstamos y bonificaciones desde un sitio aislado del backoffice (ADR-0055).

## 3. Qué cambió (lista detallada + diff resumido)

- Sitio nuevo `sites_portal_trabajadores`: activación, acceso, recuperación, cambio de clave, resumen, datos, préstamos con cuotas y bonificaciones.
- `FunctionsRrhhCuentas`: códigos de un solo uso, bloqueo por intentos, `VersionSesion` y comprobación de la cuenta, sin sesión ni salida.
- Ficha del trabajador: pestaña Portal para habilitar y bloquear.
- Archivo de GRANT por columnas para el usuario MySQL del portal (lo ejecuta el administrador).
- No cambia ninguna tabla: no hay archivo de actualización `.sql`.
- Se copian al sitio los estáticos (Bootstrap, iconos, jQuery), la fuente del captcha y la plantilla de correo del portal ciudadano.

## 4. Alternativas descartadas y porqué

- Enviar el código de activación desde el backoffice al habilitar: vence a los 15 minutos y habría que escribir códigos desde dos aplicaciones. Lo pide el trabajador en el portal.
- Cargar estáticos o el captcha desde `sites_portal_ciudadano`: acopla dos sitios que se despliegan por separado.

## 5. Impacto y compatibilidad

El portal nace apagado («Portal activo» en No). La ficha del trabajador suma una pestaña.

## 6. Validación

Ver la evidencia en `projects/recursos-humanos/tasks/TASK-017.md`. Sin verificar: GRANT con el usuario real, envío de correo y pantallas con sesión en navegador.
