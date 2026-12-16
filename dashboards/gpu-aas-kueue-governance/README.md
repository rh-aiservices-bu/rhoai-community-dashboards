# GPU-aaS Kueue Governance

Provides GPU quota governance and multi-tenant queue visibility for clusters running Kueue with RHOAI GPU-aaS attribution: quota utilization, per-flavor borrowing and lending headroom, beyond-quota tenant GPU-hours (Shape 11), Cohort totals (Shape 9), ResourceFlavor GPU tiers (Shape 10), ClusterQueue breakdown, and unadmitted workload backlog.

| | |
|---|---|
| **Purpose** | Govern GPU quotas, track borrowing/lending across Cohorts and ClusterQueues, attribute beyond-quota GPU-hours to tenants, and spot scheduling backlog. |
| **Audience** | Cluster administrators and capacity governance leads. Requires `cluster-monitoring-view` (the Perses resource name ends in `-admin`). |
| **Maintainer** | [@suhasvkashyap](https://github.com/suhasvkashyap) |
| **Format** | Perses (`perses.dev/v1alpha2`) and Grafana (`grafana.integreatly.org/v1beta1`, schemaVersion 39) |

## Tested against

| Component | Version |
|---|---|
| OpenShift AI | 3.6 (aligned with the `odh-observability` 3.7.0 GPU attribution catalog) |
| Perses CRDs | via Cluster Observability Operator, `perses.dev/v1alpha2` |
| Grafana CRDs | via Grafana Operator, `grafana.integreatly.org/v1beta1` |
| Red Hat Kueue Operator | Supported RHOAI 3.6+ release with `LocalQueueMetrics`, `AssignQueueLabelsForPods`, and `enableClusterQueueResources` enabled |
| NVIDIA GPU Operator | Certified `v25.10`+ with DCGM Exporter (`DCGM_EXPORTER_KUBERNETES=true`) |

## Required data

| | |
|---|---|
| **Datasource** | `data-science-prometheus-datasource`, supplied by the RHOAI Monitoring Stack. |
| **Metric(s)** | `accelerator_gpu_hours_allocated_by_namespace_cohort`, `accelerator_gpu_hours_allocated_by_namespace_gpu_tier`, `accelerator_gpu_hours_allocated_by_namespace_queue`, `accelerator_gpu_hours_beyond_quota_by_namespace`, `kueue_cluster_queue_resource_usage`, `kueue_cluster_queue_nominal_quota`, `kueue_local_queue_unadmitted_workloads`. |
| **Label(s)** | `namespace`, `cohort`, `gpu_tier`, `flavor`, `cluster_queue`, `label_kueue_x_k8s_io_cluster_queue_name`, `name`, `resource`. |

Prerequisites: `Monitoring` (or `DSCInitialization`) must have `spec.metrics` configured with `builtinDCGMScrapeEnabled` omitted or `true`, and kube-state-metrics must allowlist Kueue Pod labels (`kueue.x-k8s.io/cluster-queue-name`, `kueue.x-k8s.io/local-queue-name`, `kueue.x-k8s.io/queue-name`).

## Deploy

```bash
# Perses (namespace redhat-ods-monitoring is set in the manifest)
oc apply -f dashboards/gpu-aas-kueue-governance/perses/

# Grafana (requires Grafana Operator with matching dashboards: grafana selector)
oc apply -f dashboards/gpu-aas-kueue-governance/grafana/
```

Remove with:

```bash
oc delete -f dashboards/gpu-aas-kueue-governance/perses/
oc delete -f dashboards/gpu-aas-kueue-governance/grafana/
```

## Known limitations

- **Kueue is optional in RHOAI.** On clusters without Kueue or with `enableClusterQueueResources` / `LocalQueueMetrics` disabled, panels in this dashboard remain empty.
- **Beyond-quota attribution (Shape 11)** allocates ClusterQueue excess across tenants by each tenant's current allocated-GPU share of that ClusterQueue rather than historical per-workload admission decisions.
- **GPU Tier (Shape 10)** maps to Kueue `ResourceFlavor` (`flavor`), not DCGM `modelName`. Multi-tenant ClusterQueues without LocalQueue resource metrics are omitted from Shape 10 to prevent many-to-many joins.
- **Unadmitted workloads** require Kueue's `UnadmittedWorkloadsObservability` gate. Queue wait-time latency percentiles (P50/P95/P99) are not federated by the current `odh-observability` catalog and are intentionally omitted.
- Validate on a live Kueue-enabled cluster and add sanitized screenshots before merging.

## Screenshot

To be added after live cluster verification (sanitized data only).
