# Runbook Ops

## Fallo de un job

1. Revisar logs del runner (Cloud Run / Functions / Actions).
2. Confirmar secretos vigentes.
3. Re-ejecutar el entrypoint del pipeline afectado (idempotente).
4. Si el dato quedó a medias, documentar en el PR / issue antes de backfill.

## Vigilancia (Grok Bot)

Bot puede avisar si un job falló; no debe ser el motor de la carga.
