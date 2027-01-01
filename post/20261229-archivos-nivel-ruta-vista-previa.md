# Gestor de Archivos: acceso y vista previa corregidos

## Descripción

**Contexto:** parte de los usuarios veía la opción en el menú pero recibía "página no encontrada", y la vista previa no encontraba los archivos.

**Porqué:** dejar la pantalla utilizable y con los mismos niveles de permiso que el resto de la plataforma.

**Detalle:** la pantalla se abre desde el nivel de solo lectura; subir y crear carpetas requiere nivel 3 y borrar requiere nivel 4. La vista previa y la descarga apuntan a la ubicación correcta. Las instalaciones existentes deben aplicar la actualización de base de datos incluida.
