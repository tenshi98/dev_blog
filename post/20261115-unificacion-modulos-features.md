---
title: "Un solo catálogo de módulos: qué hace cada uno, qué trae y de qué depende"
tags:
  - documentación
  - módulos
  - dependencias
---

# Un solo catálogo de módulos: qué hace cada uno, qué trae y de qué depende

## Resumen

`FEATURES.md` explicaba los módulos en dos bloques separados: uno funcional y otro técnico. Ahora hay un catálogo único que va del nombre que ve el usuario a la carpeta real, sus controladores y sus dependencias, con un mapa, un inventario técnico, un diagrama de dependencias y un orden de instalación sugerido.

## Descripción

### Contexto

La documentación de funcionalidades tenía dos tablas que hablaban de lo mismo sin hablarse entre sí. Una listaba los módulos por nombre funcional —"Gestión Bodegas y Productos", "Gestión documentos mercantiles"— y su carpeta. La otra listaba las 22 carpetas reales con sus controladores e indicadores de installer, testing, widgets y functions. Para responder "¿de qué depende campañas?" había que ir a un tercer bloque, y aun así la respuesta estaba incompleta.

### Porqué

Quien lee la documentación quiere resolver una pregunta concreta: qué módulo existe, qué hace, qué piezas trae y qué necesita para funcionar. Tener la respuesta repartida en tres tablas obliga a saltar y a cruzar datos a mano. Además, la tabla de dependencias había quedado atrás respecto al código: `campanas` depende también de `cotizaciones` y de `reservas_servicios`, y `terceros` de `servicios`.

### Descripción

El documento se reorganizó en torno a una sección **Módulos** con tres niveles de lectura:

| Nivel | Qué responde |
|---|---|
| Mapa funcional | Qué módulo ve el usuario, en qué carpeta vive, qué resuelve y de qué depende. |
| Inventario real | Qué controladores, installer, testing, widgets y functions trae cada carpeta. |
| Módulos fuera del inventario | Qué funcionalidades se documentaron en otras distribuciones y aquí no existen. |

El mapa separa los 13 módulos de negocio de los 7 módulos de soporte (principal, archivos, sistema, IA, instalador, maquetación y plataforma), para que no se mezcle lo que usa un cliente con lo que sostiene la aplicación.

Después, **Dependencias entre módulos** conserva la tabla declarada en los installers y añade tres ayudas: un diagrama Mermaid, un orden de instalación sugerido en cuatro pasos y las dependencias que no están declaradas formalmente (JOIN, rutas entre controladores y helpers transversales).

Las dependencias se contrastaron contra los siete installers que declaran `ListDataModule()`; de ahí salieron las correcciones de `campanas` y `terceros`.

## Contenido del cambio

La documentación de funcionalidades deja de ser un archivo que hay que estudiar y pasa a ser una ficha que se consulta. Un lector nuevo entiende en una tabla qué módulos existen y qué necesita cada uno; un desarrollador encuentra en la tabla técnica los controladores exactos de la carpeta que va a tocar; y quien instala la plataforma tiene un orden claro para no dejar dependencias a medias.

También mejora la fiabilidad: la tabla de dependencias ya refleja lo que declaran los installers, no una versión anterior.

## Notas

Sin breaking changes ni acción requerida. Se conservó el ancla `#inventario-real-de-módulos` que usa `README.md`. Queda pendiente sincronizar `docs/architecture/core/modules-inventory.md`, que mantiene la tabla antigua de dependencias y la referencia al helper `FunctionsReservaLimpieza` sustituido por ADR-0010.
