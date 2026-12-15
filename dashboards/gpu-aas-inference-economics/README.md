# GPU-aaS Inference Economics & Energy

Combines RHOAI GPU-aaS attribution metrics (Shapes 5, 14, and Tier 1) with vLLM token counters to measure inference efficiency, unit economics, and sustainability: output tokens per second per GPU, GPU-hours per million tokens, estimated GPU cost per million tokens, energy (Wh) per million tokens, and active compute per kilowatt by GPU family.

| | |
|---|---|
| **Purpose** | Compare inference serving efficiency, GPU-hour economics, energy intensity per million tokens, and hardware performance per watt across GPU families. |
| **Audience** | MLOps engineers, AI platform architects, FinOps, and sustainability teams. Requires `cluster-monitoring-view` (the Perses resource name ends in `-admin`). |
| **Maintainer** | [@suhasvkashyap](https://github.com/suhasvkashyap) |
| **Format** | Perses (`perses.dev/v1alpha2`) and Grafana (`grafana.integreatly.org/v1beta1`, schemaVersion 39) |

## Tested against

| Component | Version |
|---|---|
| OpenShift AI | 3.6 (aligned with the `odh-observability` 3.7.0 GPU attribution catalog) |
| Perses CRDs | via Cluster Observability Operator, `perses.dev/v1alpha2` |
| Grafana CRDs | via Grafana Operator, `grafana.integreatly.org/v1beta1` |
| vLLM | RHOAI 3.6 KServe serving runtime exporting `vllm:*` metrics |
| NVIDIA GPU Operator | Certified `v25.10`+ with DCGM Exporter (`DCGM_EXPORTER_KUBERNETES=true`) |

## Required data

| | |
|---|---|
| **Datasource** | `data-science-prometheus-datasource`, supplied by the RHOAI Monitoring Stack. |
| **Metric(s)** | `accelerator_gpu_hours_allocated_by_served_model`, `accelerator_gpu_hours_utilized`, `accelerator_gpu_power_usage_watts`, `accelerator_gpu_energy_watt_seconds_by_namespace` (from RHOAI built-in DCGM attribution); `vllm:generation_tokens_total`, `vllm:prompt_tokens_total` (from vLLM serving runtimes). |
| **Label(s)** | `namespace`, `served_model`, `modelName`. |

Prerequisites: `Monitoring` (or `DSCInitialization`) must have `spec.metrics` configured with `builtinDCGMScrapeEnabled` omitted or `true`, and vLLM pods must be scraped into the Data Science MonitoringStack.

## Deploy

```bash
# Perses (namespace redhat-ods-monitoring is set in the manifest)
oc apply -f dashboards/gpu-aas-inference-economics/perses/

# Grafana (requires Grafana Operator with matching dashboards: grafana selector)
oc apply -f dashboards/gpu-aas-inference-economics/grafana/
```

Remove with:

```bash
oc delete -f dashboards/gpu-aas-inference-economics/perses/
oc delete -f dashboards/gpu-aas-inference-economics/grafana/
```

## Known limitations

- **Namespace-level efficiency joins:** vLLM's `model_name` label often differs from KServe's `served_model` label (`InferenceService` / `LLMInferenceService` name), so tokens/s per GPU and GPU-hours per million tokens join at the `namespace` level.
- **Mixed-workload namespaces affect energy per million tokens:** `accelerator_gpu_energy_watt_seconds_by_namespace` (Shape 14) sums all GPU energy in a namespace. If a namespace runs both training and inference, energy per million tokens includes non-inference GPU energy.
- **vLLM metric prefix:** This dashboard queries `vllm:generation_tokens_total` and `vllm:prompt_tokens_total`. Clusters exposing `kserve_vllm:*` recording rules only will need those names substituted.
- **Estimated GPU cost defaults to $0:** Set the `GPU $/hr` variable to a plain USD number to populate unit cost panels.
- **Performance per watt** requires both DCGM power reporting (`DCGM_FI_DEV_POWER_USAGE`) and profiling (`DCGM_FI_PROF_GR_ENGINE_ACTIVE`).
- Validate on a live cluster with GPU inference workloads and add sanitized screenshots before merging.

## Screenshot

To be added after live cluster verification (sanitized data only).
