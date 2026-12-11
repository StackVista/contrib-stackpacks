## Collect server metrics

Install the Kubernetes StackPack and agent so the NetBird namespace exists in topology. Enable OpenTelemetry Prometheus scraping and ServiceMonitor discovery in the agent. Grant the collector access to discover the Services and reach their internal metrics ports. Merge these values into the upstream NetBird split-server chart:

```yaml
fullnameOverride: netbird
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

With `fullnameOverride: netbird`, the Services and Deployments are named `netbird-management`, `netbird-signal` and `netbird-relay` for any Helm release name. Leave `nameOverride` unset or set it to `netbird` so the pod labels match the NetBird metrics tabs.

Open a management, signal or relay pod and select **Metrics → NetBird**. Its `app.kubernetes.io/name` topology label must match `netbird-management`, `netbird-signal` or `netbird-relay`. In Metrics Explorer, check the labels on each scrape target:

```promql
count by (k8s_cluster_name, k8s_namespace_name, k8s_pod_name, namespace, pod, service) (
  up{service=~"netbird-(management|signal|relay)"}
)
```

Pod charts and the pod scrape monitor use `service`, `k8s_cluster_name` and either `k8s_namespace_name`/`k8s_pod_name` or `namespace`/`pod`. These values must identify the pod in topology. The namespace monitors and dashboard use `k8s_cluster_name` and `k8s_namespace_name`, with one installation per namespace.

Open **Dashboards → NetBird** and select the cluster and namespace. Exercise a peer connection and check the charts. Some counters first appear after the corresponding event.

The pod monitor warns when all observed scrapes for a pod failed within the last five minutes. The namespace monitor warns when any NetBird Service had no successful scrape across its replicas in that window. To also detect a Service missing from discovery, ingest `kube_deployment_spec_replicas` with `deployment`, `k8s_cluster_name`, and `k8s_namespace_name` labels. The namespace monitor then checks each of the three named Deployments with a positive desired replica count.
