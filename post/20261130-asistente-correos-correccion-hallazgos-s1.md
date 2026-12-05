# 2026-11-30 - Asistente Correos: corrección de hallazgos S1

- `functions/InternalFunctionsAsistenteCorreosPlantillas.php`: validación HTML con lista blanca (R-S1-2); lectura de marca sin PDO (R-S1-5).
- `functions/InternalFunctionsAsistenteCorreosLimites.php`: lectura con QueryBuilder (R-S1-5).
- `functions/agente/Support/NetworkGuard.php`: IPv6 con IPv4 embebida, https y sin credenciales en URL, `deny` con campo (R-S1-3/4/11).
- `functions/agente/Mail/MailSourceFactory.php`: `folder` solo con `ASISTENTE_CORREOS_PRUEBAS` (R-S1-8).
- `installer/.htaccess` nuevo; `vendors/libs/asistente-correos/composer.json` y `composer.lock` (hash) con guzzle (R-S1-9).
- `testing/`: casos nuevos en Plantillas y MotorConexiones; Limites sin `->pdo()`.
- `projects/asistente-correos/validation/validation.md`: notas «Corregido» en Revisión S1.
