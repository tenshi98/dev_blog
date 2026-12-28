---
title: "Especificación del buscador interno con captura por web scraping"
tags:
  - sdd
  - buscador
  - web-scraping
  - fulltext
---

# Especificación del buscador interno con captura por web scraping

## Resumen

Se redactó la especificación SDD completa del proyecto `projects/buscador/`: un buscador interno al estilo de Google que captura por web scraping las páginas que registra el administrador, indexa su contenido real y lo ofrece en un sitio público con resultados ordenados por relevancia. Todavía no hay código: la spec espera la aprobación del usuario.

## Descripción

### Contexto

coreEngine no tenía buscador interno. El usuario aprobó un plan con las decisiones de fondo (scraping con botón y cron, lista blanca de dominios, `spatie/crawler` 9.x con `symfony/dom-crawler`, solo HTML del servidor, sitio público sin login y modo de ejecución `frontera`). Faltaba convertirlo en requisitos, specs, arquitectura y tasks ejecutables.

### Porqué

Un módulo nuevo con sitio y helpers compartidos es una petición SDD: no se programa sin spec aprobada. Además, el objetivo (distinguir una página que *habla de* un tema de otra que solo lo nombra) exige decisiones técnicas precisas sobre extracción, índice y puntaje.

### Descripción

- Tres piezas: módulo admin `buscador` (dominios, páginas semilla, captura, índice, sinónimos e informe), sitio `sites_buscador_web` (copia de `sites_frucomex_legal`, rutas GET) y helpers `FunctionsBuscadorTexto`, `Indexador`, `Captura` y `Motor` en `functions_commons`.
- 9 tablas `buscador_*` con 24 índices justificados; 6 índices FULLTEXT en la tabla del índice para ponderar título, encabezados, palabras clave, descripción y cuerpo por separado.
- Puntaje: `100·título + 80·encabezados + 60·palabras clave + 50·descripción + 30·cuerpo` (relevancia de InnoDB en modo natural) más bonos por recencia y clics y ajustes manuales; filtro en modo booleano con prefijos, sinónimos, frases y exclusiones; respaldo `LIKE` y «¿Quiso decir?» por Levenshtein.
- Seguridad del crawler: lista blanca, validación DNS de todas las IP, bloqueo de IP privadas salvo permiso expreso, rangos de metadatos siempre bloqueados, redirecciones revalidadas, IP fijada en la conexión, topes de tamaño y tiempo y respeto de `robots.txt`.
- 15 tasks de entregable, desde el installer hasta la Revisión general, con valores, criterios y verificación.

## Contenido del cambio

La spec deja decidido cómo se captura (cola persistente reanudable, exclusión mutua por semilla, transacción por página), cómo se indexa (upsert por hash de URL, sin reescrituras cuando el contenido no cambia, vocabulario incremental exacto) y cómo se busca y se muestra (resaltado con `<mark>` sobre texto escapado, resumen centrado en la coincidencia, autocompletar, búsqueda avanzada, paginación por puntaje y redirección contada al resultado). La autorevisión cruza cada requisito con las tasks y declara los huecos y los cinco fallos más probables que habrá que verificar al cierre.

## Notas

Sin breaking changes ni acción requerida. Antes de implementar, el usuario debe aprobar la spec, revisar las 32 decisiones propias y responder (o aceptar los valores provisionales de) las cuatro preguntas abiertas del `README.md` del proyecto. Memoria técnica: `docs/history/2026-12-17_buscador-spec-sdd--architect.md`.

Actualización del mismo día: el usuario resolvió las preguntas abiertas. El sitio público usará una cuenta de base de datos propia de mínimo privilegio (solo lectura del índice, alta de consultas y contadores de clics), las consultas se conservarán 365 días con una purga diaria por cron, el menú tendrá su propia categoría «Buscador» y, de momento, el sitio solo se publica en local.

Segunda actualización del mismo día: el proyecto pasa a llamarse `searchIndexer` en todas sus piezas técnicas (módulo, sitio `sites_searchIndexer_web`, tablas `searchindexer_*` y helpers `FunctionsSearchIndexer*`) y ahora vive en `projects/searchIndexer/`. Los textos que ve el usuario siguen diciendo «Buscador».
