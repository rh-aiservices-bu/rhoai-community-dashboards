# GPU-aaS Capacity & Efficiency

Tracks cluster GPU capacity, allocation versus actual compute utilization, sustained idle GPU-hours, framebuffer saturation, shared time-sliced devices, and hardware health using the RHOAI GPU-aaS attribution recording rules.

| | |
|---|---|
| **Purpose** | Identify overprovisioning, idle GPU waste, rightsizing candidates, and GPU capacity saturation by GPU family and tenant. |
| **Audience** | Infrastructure engineers and cluster administrators. Requires `cluster-monitoring-view` (the Perses resource name ends in `-admin`). |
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
| **Datasource** | `data-science-prometheus-datasource` (primary) and `cluster-prometheus-datasource` (OCP node capacity and allocatable panels only, kept separate with no cross-datasource joins). |
| **Metric(s)** | `accelerator_gpu_hours_allocated`, `accelerator_gpu_hours_utilized`, `accelerator_gpu_hours_allocated_by_cluster`, `accelerator_gpu_hours_allocated_by_model`, `accelerator_gpu_hours_allocated_by_namespace`, `accelerator_gpu_hours_allocated_by_device`, `accelerator_gpu_hours_active_by_namespace`, `accelerator_gpu_hours_idle_by_namespace`, `accelerator_gpu_memory_allocated_bytes_by_namespace`, `accelerator_gpu_memory_used_bytes_by_namespace`, `accelerator_gpu_utilization`, `accelerator_temperature_celsius`, `accelerator_gpu_clock_throttle_reason`, `accelerator_gpu_xid_errors`, `accelerator_gpu_ecc_dbe_volatile_total` (from RHOAI Monitoring Stack built-in DCGM scrape); `kube_node_status_capacity` and `kube_node_status_allocatable` (from OCP Monitoring). |
| **Label(s)** | `namespace`, `pod`, `modelName`, `UUID`, `gpu`, `hostname`, `node`, `reason`. |

Prerequisites: `Monitoring` (or `DSCInitialization`) must have `spec.metrics` configured with `builtinDCGMScrapeEnabled` omitted or `true`.

## Deploy

```bash
# Perses (namespace redhat-ods-monitoring is set in the manifest)
oc apply -f dashboards/gpu-aas-capacity-efficiency/perses/

# Grafana (requires Grafana Operator with matching dashboards: grafana selector)
oc apply -f dashboards/gpu-aas-capacity-efficiency/grafana/
```

Remove with:

```bash
oc delete -f dashboards/gpu-aas-capacity-efficiency/perses/
oc delete -f dashboards/gpu-aas-capacity-efficiency/grafana/
```

## Known limitations

- Active and idle GPU-hours (Shape 12) require the DCGM profiling module (`DCGM_FI_PROF_GR_ENGINE_ACTIVE`). Allocated GPUs without profiler coverage are shown as **Profiler-Uncovered (Unknown)** rather than counted as idle.
- GPU-hour range totals integrate 15-second recording-rule samples (`sum_over_time(...[$__range]) * 15 / 3600`). Missing scrape samples are absent rather than zero.
- MIG slice attribution (Shape 8) is deferred in the catalog. Time-sliced GPU sharing appears as values greater than `1` in `accelerator_gpu_hours_allocated_by_device`.
- ECC and clock-throttle panels require enabling `DCGM_FI_DEV_ECC_DBE_VOL_TOTAL` and `DCGM_EXP_CLOCK_EVENTS_COUNT` in the DCGM Exporter CSV; otherwise those panels stay empty.
- Perses and Grafana versions intentionally diverge in visualization types: Grafana includes bar gauges and richer multi-column tables, while Perses uses COO-supported `StatChart`, `TimeSeriesChart`, and `Table` panels.
- Validate on a live cluster with `spec.metrics` enabled and add sanitized screenshots before merging.

## Screenshot

To be added after live cluster verification (sanitized data only).
