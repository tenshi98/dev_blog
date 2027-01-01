# 2026-12-31 — RRHH: informe de asistencia y widget del día

## Descripción

- **Contexto**: faltaba el informe de asistencia (RF-054). Además, una IP que había entrado una vez quedaba exenta del bloqueo global para siempre.
- **Porqué**: ver horas, atrasos y ausencias, y limitar esa exención.
- **Detalle**:
  - Informe de asistencia con filtros y Excel; señala marcas por revisar y no verificadas.
  - Widget con presentes, atrasados y ausentes del día.
  - La exención por IP caduca a los 90 días sin ingresos y un cron borra las filas antiguas.
  - Suites sin ejecutar.
