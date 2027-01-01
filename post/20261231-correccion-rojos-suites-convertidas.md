# Pruebas convertidas: corregidos los cinco fallos

## Descripción

### Contexto

La primera ejecución de las suites pasadas a PHPUnit dejó cinco pruebas en rojo.

### Porqué

Había que saber si eran defectos de la aplicación o de las pruebas.

### Descripción

Las cinco eran de las pruebas: expectativas mal trasladadas o datos de prueba incompletos. Se corrigieron sin quitar exigencias y pasan con `--fallidas`. Queda la pasada completa de comprobación.
