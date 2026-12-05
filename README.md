# lakeheuse-sismico-aovivo
Pipeline medalhão de terremotos no Databricks

## Estrutura

```
.
├── databricks.yml                     # bundle: nome e targets (dev, prod)
├── resources/
│   └── pipeline_sismico.job.yml       # job pipeline_terremotos (serverless)
└── src/
    ├── bronze_ingestao.py             # API USGS/EMSC -> landing -> sismos.bronze.<fonte>_raw
    ├── 03_silver.py                   # MERGE em sismos.silver.eventos
    └── 04_gold.py                     # agregados em sismos.gold
```

Fluxo do job: `bronze_usgs` e `bronze_emsc` em paralelo → `silver_usgs` → `silver_emsc` → `gold`.

## Uso

```
databricks bundle validate -t dev --profile <perfil>
databricks bundle deploy   -t dev --profile <perfil>
databricks bundle run pipeline_terremotos -t dev --profile <perfil>
```
