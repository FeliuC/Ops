# Contrato de datos (Ops → Anal)

## Principios

1. Ops carga; Anal modela.
2. Tablas crudas son append/overwrite controlado, con `loaded_at` / `source_system`.
3. No renombrar columnas de staging sin avisar a Anal.
4. IDs externos se preservan como string cuando el origen los trata así.

## Sistemas

| Sistema | Rol en la carga | Destino típico |
|---------|-----------------|----------------|
| Shopify | pedidos, productos, clientes | BigQuery raw |
| Zoho | compras / inventario / contabilidad | BigQuery raw |
| BigQuery | destino de staging | datasets raw/staging |

Detalle de tablas: se documentará al migrar cada pipeline.
