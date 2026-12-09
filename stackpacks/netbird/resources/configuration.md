## Collect server metrics

Install the Kubernetes StackPack and agent so the NetBird namespace exists in topology. Enable OpenTelemetry Prometheus scraping and ServiceMonitor discovery in the agent. Grant the collector access to discover the Services and reach their internal metrics ports. Merge these values into the upstream NetBird split-server chart:

```yaml
backend:
  split:
    management:
      metrics: {enabled: true}
    signal:
      metrics: {enabled: true}
    relay:
      config:
        metrics: {enabled: true}
metrics:
  serviceMonitor:
    enabled: true
    labels: {observability.suse.com/agent: scrape}
    interval: 30s
```

Open a management, signal or relay pod and select **Metrics → NetBird**. Its `app.kubernetes.io/name` topology label must match `netbird-management`, `netbird-signal` or `netbird-relay`. In Metrics Explorer, check the labels on each scrape target:

```promql
count by (k8s_cluster_name, k8s_namespace_name, k8s_pod_name, namespace, pod, service) (
  up{service=~"netbird-(management|signal|relay)"}
)
```

Pod charts and the pod scrape monitor use `service`, `k8s_cluster_name` and either `k8s_namespace_name`/`k8s_pod_name` or `namespace`/`pod`. These values must identify the pod in topology. The namespace monitors and dashboard use `k8s_cluster_name` and `k8s_namespace_name`, with one installation per namespace. They also accept the existing `netbird_component` label for custom Service names.

Open **Dashboards → NetBird** and select the cluster and namespace. Exercise a peer connection and check the charts. Some counters first appear after the corresponding event. A failed scrape produces a warning after five minutes. To also detect a service removed from discovery, ingest `kube_deployment_spec_replicas` with `deployment`, `k8s_cluster_name`, and `k8s_namespace_name` labels. The inventory fallback recognizes the default `netbird-management`, `netbird-signal` and `netbird-relay` Deployment names with a positive desired replica count.
