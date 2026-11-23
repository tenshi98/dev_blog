---
title: "La protección CSRF de los sitios públicos ya no es decorativa"
tags:
  - seguridad
  - csrf
  - sitios
  - sesiones
---

# La protección CSRF de los sitios públicos ya no es decorativa

## Resumen

Tener las claves de CSRF en la configuración no protegía nada: faltaba ejecutar la comprobación. Ahora `ControllerWeb` valida el token antes de cada petición de escritura, los seis sitios arrancan la sesión y los formularios de contacto y partidas envían el token.

## Descripción

### Contexto

Los seis `ConfigAPP.php` de `sites_*` ya declaraban `csrfEnabled` y `N_MaxItems`. La revisión anterior dejó claro que ese era solo el primer paso: el código que debía leer y aplicar esa configuración no se ejecutaba.

En concreto:

- `vendors/application/controller/ControllerWeb.php` no declaraba `beforeroute()`.
- Cuatro bootstraps (`digitalCreations_web`, `enConstruccion`, `frucomex_legal`, `frucomex_web`) no cargaban `CsrfToken.php`, no iniciaban sesión y no publicaban `$CSRF_TOKEN`.
- Los formularios de `digitalCreations_web` y `frucomex_web` no enviaban token.
- `sites_frucomex_web/app/config/ConfigAPP.php` declaraba `N_MaxItems` dos veces (2500 y 10000).

### Porqué

El usuario pidió cerrar los puntos 1 a 5 de la revisión de configuración de los sitios: que la validación CSRF fuera efectiva, que los bootstraps estuvieran completos, que los formularios enviaran el token, que `frucomex_web` no quedara con un fallo latente y que no hubiera claves duplicadas.

La motivación de fondo es que un token configurado pero no comprobado da una falsa sensación de seguridad. Y una sesión sin iniciar hace que el token no exista: el formulario enviaría el campo, pero la validación no tendría contra qué compararlo.

### Descripción

1. Validación central. Se añadió `ControllerWeb::beforeroute($f3 = null, $params = null)`, que llama a `CsrfToken::guard($f3)` con el mismo patrón que `ControllerBase`. Al ser la clase base de los controladores `main` de los sitios, la validación ocurre en un único punto y las llamadas internas entre controladores heredan el contexto ya validado, sin cambiar firmas.

2. Arranque de sesión. En los cuatro bootstraps que faltaban se carga `CsrfToken.php`, se configura una cookie de sesión endurecida (`HttpOnly`, `SameSite=Lax` y `Secure` cuando la petición es HTTPS), se llama a `session_start()` y se publica `$f3->set('CSRF_TOKEN', CsrfToken::getToken($f3))`.

3. Formularios y AJAX. En `digitalCreations_web` y `frucomex_web` se añadió `<meta name="csrf-token">`, un campo oculto `_token` en los formularios de escritura y una cabecera `X-CSRF-Token` en `SendDataForms`. En `frucomex_web` se hizo también en `header_partida.php`, que es la plantilla que usa la página de partidas.

4. Riesgo de `frucomex_web`. El POST `/partida/update` ya no puede fallar por falta de `CsrfToken`: el bootstrap carga la clase y la sesión existe antes de que se ejecute el controlador.

5. `N_MaxItems` duplicado. Se dejó una sola declaración con valor 10000, que es el valor que PHP usaba de forma efectiva. Así se elimina la ambigüedad sin cambiar el comportamiento.

Como efecto colateral necesario, se corrigieron los `.env` de `digitalCreations_web`, `enConstruccion` y `frucomex_legal`: `SOFTWARE_SLOGAN` tenía un valor con espacios sin comillas y phpdotenv abortaba el arranque.

Evidencias:

- `php -l` sin errores en todos los PHP modificados y `node --check` en los dos `functions.js`.
- `POST` sin token en `csjpro_web`, `stepclean_web`, `digitalCreations_web` y `frucomex_web` devuelve el cuerpo `{"status":419,"message":"Token de seguridad inválido o expirado..."}`.

## Contenido del cambio

Antes, un formulario podía enviarse desde cualquier otro sitio en nombre del visitante y la aplicación lo aceptaba. Ahora, cada petición de escritura debe llevar el token que el servidor generó para esa sesión. Si falta o no coincide, la respuesta es 419 y no se ejecuta la acción.

Para el visitante no cambia nada visible: el token viaja en un campo oculto o en una cabecera que pone el propio JavaScript de la página.

## Notas

Sin breaking changes para el usuario final.

Acción requerida para quien añada un sitio nuevo: su `public/index.php` debe cargar `CsrfToken.php`, iniciar sesión con cookie endurecida y publicar `$CSRF_TOKEN`; y sus formularios de escritura deben enviar `_token` o `X-CSRF-Token`. Si un controlador define su propio `beforeroute()`, debe llamar a `parent::beforeroute($f3, $params)`.

Pendiente fuera de este cambio (no autorizado en la sesión):

- `sites_frucomex_web` sigue fallando en `POST /partida/update` por `ConfigAPP::APP['uploadFolder']` ausente (`LocalStorageDriver.php:29`). No es un problema de CSRF.
- `sites_frucomex_aplication_admin` no arranca porque su `.env` conserva `SOFTWARE_SLOGAN=Software Modular` sin comillas.
- El Apache local convierte los códigos HTTP 418 y 419 en 500. El cuerpo JSON sí conserva `status: 419`.
