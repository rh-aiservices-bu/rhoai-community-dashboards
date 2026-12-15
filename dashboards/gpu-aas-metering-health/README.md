# GPU-aaS Metering Health

Audits GPU billing telemetry integrity before Thanos export or chargeback reporting: DCGM scrape availability, missing telemetry percentage, profiler coverage, attribution completeness across Shapes 4, 5, 9, 10, and workload type, physical-versus-attributed device reconciliation, and time-sliced GPU detection.

| | |
|---|---|
| **Purpose** | Detect scrape gaps, missing pod-mapping or profiler coverage, and incomplete billing labels so undercounts are reconciled outside Prometheus before invoicing. |
| **Audience** | Platform SREs, observability administrators, and FinOps auditors. Requires `cluster-monitoring-view` (the Perses resource name ends in `-admin`). |
| **Maintainer** | [@suhasvkashyap](https://github.com/suhasvkashyap) |
| **Format** | Perses (`perses.dev/v1alpha2`) and Grafana (`grafana.integreatly.org/v1beta1`, schemaVersion 39) |

## Tested against

| Component | Version |
|---|---|
| OpenShift AI | 3.6 (aligned with the `odh-observability` 3.7.0 GPU attribution catalog) |
| Perses CRDs | via Cluster Observability Operator, `perses.dev/v1alpha2` |
| Grafana CRDs | via Grafana Operator, `grafana.integreatly.org/v1beta1` |
| NVIDIA GPU Operator | Certified `v25.10`+ with DCGM Exporter (`DCGM_EXPORTER_KUBERNETES=true`) |

## Required data

| | |
|---|---|
| **Datasource** | `data-science-prometheus-datasource`, supplied by the RHOAI Monitoring Stack. |
| **Metric(s)** | `accelerator_dcgm_scrape_up`, `accelerator_dcgm_scrape_availability`, `accelerator_gpu_utilization`, `accelerator_gpu_hours_allocated`, `accelerator_gpu_hours_allocated_by_cluster`, `accelerator_gpu_hours_allocated_by_application`, `accelerator_gpu_hours_allocated_by_served_model`, `accelerator_gpu_hours_allocated_by_namespace_cohort`, `accelerator_gpu_hours_allocated_by_namespace_gpu_tier`, `accelerator_gpu_hours_allocated_by_namespace_workload_type`, `accelerator_gpu_hours_active_by_namespace`, `accelerator_gpu_hours_idle_by_namespace`, `accelerator_gpu_hours_allocated_by_device`. |
| **Label(s)** | `node`, `component`, `instance`, `namespace`, `modelName`, `UUID`, `gpu`. |

Prerequisites: `Monitoring` (or `DSCInitialization`) must have `spec.metrics` configured with `builtinDCGMScrapeEnabled` omitted or `true`.

## Deploy

```bash
# Perses (namespace redhat-ods-monitoring is set in the manifest)
oc apply -f dashboards/gpu-aas-metering-health/perses/

# Grafana (requires Grafana Operator with matching dashboards: grafana selector)
oc apply -f dashboards/gpu-aas-metering-health/grafana/
```

Remove with:

```bash
oc delete -f dashboards/gpu-aas-metering-health/perses/
oc delete -f dashboards/gpu-aas-metering-health/grafana/
```

## Known limitations

- **Scrape health is evidence, not a correction factor.** Per the `odh-observability` accounting contract, absent samples are not converted to zero and should not be backfilled without an auditable exporter-side record.
- **Per-replica visibility:** `accelerator_dcgm_scrape_availability` uses `max by (node, component)`, which answers whether at least one collector view succeeded. Use the `accelerator_dcgm_scrape_up` panel by `instance` to spot individual collector replica failures.
- **Dimension coverage percentages** below 100% are expected when workloads do not use every optional dimension (for example, training clusters without KServe served models will show 0% served-model coverage).
- **Physical vs. attributed GPU difference** includes genuinely idle/free GPUs; compare against running GPU pod counts before assuming broken `DCGM_EXPORTER_KUBERNETES=true` pod mapping.
- Validate on a live cluster with `spec.metrics` enabled and add sanitized screenshots before merging.

## Screenshot

To be added after live cluster verification (sanitized data only).
