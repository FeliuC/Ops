# FeliuC Ops

Carga y sincronización entre sistemas (Shopify, Zoho, BigQuery, etc.).

**Alcance:** solo movimiento de datos. No define KPIs ni dashboards — eso vive en [FeliuC/Anal](https://github.com/FeliuC/Anal).

## Estructura

```
pipelines/     # jobs de carga por sistema
  shopify/
  zoho/
  bigquery/
shared/        # clientes, auth helpers, utilidades
schedules/     # definición de cron / Cloud Scheduler (docs + JSON)
config/        # config de ejemplo (sin secretos)
scripts/       # entrypoints locales / CI
docs/          # contratos de tablas y runbooks
```

## Contrato con Analytics

- Ops escribe tablas crudas / staging en BigQuery.
- Anal solo lee y modela (views, métricas, dashboards).
- Los secretos no van en el repo: Secret Manager / variables de entorno.

## Ejecución

Los scripts de este repo corren en un scheduler (p. ej. Google Cloud Scheduler + Cloud Run/Functions), no en la máquina de Grok Bot ni como Automations de Cloud Agent para ETL recurrente.

## Estado

Esqueleto inicial. Los cron/scripts actuales de Grok Bot se inventariarán y migrarán aquí.
