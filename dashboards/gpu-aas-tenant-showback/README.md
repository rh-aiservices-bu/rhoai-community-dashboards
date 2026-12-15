# GPU-aaS Tenant Showback

Provides multi-tenant GPU consumption and showback visibility across namespaces, applications, served models, training/batch workload types, controller owners, GPU memory, power, and energy using RHOAI GPU-aaS attribution metrics.

| | |
|---|---|
| **Purpose** | Support enterprise showback and workload attribution by tenant (`namespace`), application, served model, and workload type, with an optional user-configured hourly GPU rate. |
| **Audience** | FinOps engineers, platform owners, and project leads. Uses only namespace-preserving recording rules (no `-admin` suffix), so tenant users see their authorized namespaces via the RHOAI Thanos proxy (`8443`) while cluster admins see all namespaces (`8444`). |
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
| **Metric(s)** | `accelerator_gpu_hours_allocated`, `accelerator_gpu_hours_allocated_by_namespace`, `accelerator_gpu_hours_allocated_by_application`, `accelerator_gpu_hours_allocated_by_served_model`, `accelerator_gpu_hours_allocated_by_device`, `accelerator_gpu_hours_allocated_by_namespace_workload_type`, `accelerator_gpu_hours_active_by_namespace`, `accelerator_gpu_hours_idle_by_namespace`, `accelerator_gpu_memory_allocated_bytes_by_namespace`, `accelerator_gpu_memory_used_bytes_by_namespace`, `accelerator_gpu_power_usage_watts_by_namespace`, `accelerator_gpu_energy_watt_seconds_by_namespace`, `accelerator_pod_owner`. |
| **Label(s)** | `namespace`, `pod`, `application`, `served_model`, `workload_type`, `modelName`, `UUID`, `owner_kind`, `owner_name`. |

Prerequisites: `Monitoring` (or `DSCInitialization`) must have `spec.metrics` configured with `builtinDCGMScrapeEnabled` omitted or `true`.

## Deploy

```bash
# Perses (namespace redhat-ods-monitoring is set in the manifest)
oc apply -f dashboards/gpu-aas-tenant-showback/perses/

# Grafana (requires Grafana Operator with matching dashboards: grafana selector)
oc apply -f dashboards/gpu-aas-tenant-showback/grafana/
```

Remove with:

```bash
oc delete -f dashboards/gpu-aas-tenant-showback/perses/
oc delete -f dashboards/gpu-aas-tenant-showback/grafana/
```

## Known limitations

- **Blended hourly GPU rate defaults to 0.** Set the `GPU $/hr` variable to a plain USD number to estimate allocated and idle GPU costs. Multi-tier rate cards (different prices per GPU family) and BU/cost-center mappings belong in an external billing pipeline (such as the `odh-observability` Thanos CSV export).
- **Shape 4 (application) and Shape 5 (served model)** omit pods lacking `rhoai.opendatahub.io/application` / `app.kubernetes.io/name` or `serving.kserve.io/inferenceservice` / `llminferenceservice` labels. Those pods remain counted in Shape 2 (`by_namespace`).
- **Workload type** (`accelerator_gpu_hours_allocated_by_namespace_workload_type`) covers `batch/v1/Job`, `PyTorchJob`, `TrainJob`, and `RayJob` (RayCluster workers require KubeRay's `kuberay_cluster_info`). Workbenches and other controllers appear in Shape 2 and the owner-join view rather than `workload_type`.
- **Active and idle GPU-hours** require DCGM profiling (`DCGM_FI_PROF_GR_ENGINE_ACTIVE`). Uncovered devices are excluded from idle rather than assumed idle.
- **GPU-hour and energy integration** uses the 15-second recording-rule interval (`* 15 / 3600` for GPU-hours; `/ 3600000` for kWh). Memory metrics are instantaneous byte gauges and are never integrated.
- Validate on a live cluster with `spec.metrics` enabled and add sanitized screenshots before merging.

## Screenshot

To be added after live cluster verification (sanitized data only).
