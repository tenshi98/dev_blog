---
title: "Automatizaciones: ya está el motor, los conectores y el catálogo de nodos (primera entrega)"
tags:
  - sdd
  - automatizaciones
  - p8p
  - oauth
  - seguridad
---

# Automatizaciones: ya está el motor, los conectores y el catálogo de nodos (primera entrega)

## Resumen

Primera entrega del proyecto Automatizaciones. El admin ya incluye el motor de workflows P8P con sus 84 nodos, el módulo `automatizaciones` instalable (tablas, permisos y rutas), la configuración en «Opciones del sistema» y dos pantallas de mantenimiento: **nodos** y **conectores** (credenciales de servicios externos, con OAuth2). Todavía no se pueden crear ni ejecutar workflows desde la interfaz: eso llega en la siguiente entrega.

## Descripción

### Contexto

El proyecto `projects/automatizaciones-p8p/` integra P8P en el backoffice con funcionalidad tipo n8n. La especificación quedó aprobada (ver `docs/change_logs/20261222-automatizaciones-p8p-spec-sdd.md` y `docs/change_logs/20261222-automatizaciones-p8p-decisiones-notificaciones.md`) y se implementó en rebanadas. Esta es la primera.

### Porqué

Antes de poder diseñar workflows hacen falta los cimientos: el motor, un sitio donde guardar credenciales de forma segura, un catálogo de nodos que se pueda ampliar sin programar y protecciones para que un workflow no pueda atacar la red interna.

### Descripción

- **Motor**: P8P se incorpora como librería del módulo, con sus 84 nodos, y comparte la conexión a la base de datos del admin. Las credenciales de los conectores se guardan cifradas.
- **Instalación**: el módulo crea 9 tablas, 5 permisos y 65 rutas. La configuración tiene una pestaña nueva, «Automatizaciones», con 13 ajustes (límites, plazos y lista de hosts permitidos). Hay dos plantillas de correo nuevas (error de un workflow y correo enviado desde un workflow). El módulo queda fuera del MCP y de los tokens de API.
- **Catálogo de nodos en base de datos**: se puede activar o desactivar cada nodo, cambiar sus textos y crear nodos HTTP nuevos rellenando un formulario, sin escribir código. Un nodo desactivado deja de aparecer y de ejecutarse.
- **Protección contra SSRF**: los nodos que llaman a direcciones indicadas por el usuario o por un conector rechazan IP privadas, bucle local y servicios de metadatos, salvo hosts permitidos expresamente. Las redirecciones se revalidan en cada salto. Telegram y FTP/SFTP verifican siempre el certificado.
- **OAuth2**: un conector puede conectarse a un proveedor (Google, Microsoft y otros) con un flujo seguro. Los tokens se guardan cifrados y se renuevan solos poco antes de vencer. Si el proveedor emite tokens que no caducan (como Slack), el conector se considera vigente. Por seguridad, el admin exige una URL pública `https` para recibir webhooks y para la vuelta de OAuth (se permite `http` en un host local de desarrollo).
- **Mantenedor de nodos**: lista, ficha, alta de nodos declarativos, edición de textos, activar o desactivar, sincronizar el catálogo con el código y «Probar» un nodo con datos reales antes de usarlo.
- **Mantenedor de conectores**: alta, edición, cambio del secreto, «Conectar» y «Desconectar» para OAuth2, y borrado bloqueado mientras un workflow o un disparador lo use. Nunca se muestran los secretos. Si se cambia el cliente o las URL de un conector OAuth2 ya conectado, se desconecta y se borran sus tokens.

## Contenido del cambio

Para quien administra el sistema:

- tras actualizar hay que ejecutar «Instalar/Actualizar» del módulo Automatizaciones;
- en «Opciones del sistema» aparece la pestaña «Automatizaciones»;
- aparecen las pantallas «Nodos» y «Conectores», con permisos propios.

Todo está probado con pruebas automáticas por línea de comandos (más de 3.000 casos entre las siete suites del módulo, sin fallos). Las pantallas todavía no se han revisado con un navegador real; esa comprobación queda para el cierre del proyecto.

## Notas

Sin breaking changes: el módulo es nuevo. Se tocaron, de forma aditiva, el servicio de configuración del sistema, el catálogo de plantillas de correo y las listas de exclusión del MCP y de los tokens. Pendiente: la revisión independiente de esta entrega, las tareas de worker y disparadores (TASK-004 a TASK-006) y la rebanada siguiente (workflows, API del editor, editor visual e informe de ejecuciones).

Entradas relacionadas:

- `docs/history/2026-12-22_automatizaciones-p8p-rebanada-1--developer.md`
- `docs/history/2026-12-22_automatizaciones-p8p-spec-sdd--architect.md`
- `docs/change_logs/20261222-automatizaciones-p8p-spec-sdd.md`
