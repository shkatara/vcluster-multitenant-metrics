# One Prometheus, Many Tenant Clusters: How Syncing Gives Every Team Its Own Metrics

Every team on your platform is either paying for memory it never uses, or about to run out of memory that nobody warned it about. Without per-team metrics, you can't tell which. And the usual fix, running a Prometheus inside every tenant cluster, multiplies your monitoring footprint and requires granting each tenant's control plane a cluster-wide `nodes/proxy` permission on your underlying cluster.

Another challenge is bootstrapping a metrics stack in temporary tenant clusters that spin up during CI runs or preview environments and get torn down hours later.

In this article, you'll learn how to scrape once on the control plane cluster, give every team a scoped view of its own data, route every alert to the team that owns it, and capture metrics from short-lived tenant clusters without installing a monitoring stack inside them.

It is written for platform engineers and SREs who run multiple teams on tenant clusters created with the open-source tool vCluster.

By the end, you'll have a three-tenant lab you can reproduce on a laptop, and you'll know how to:

- rewrite scraped pod and namespace labels into the names each tenant expects,
- give each tenant a read-only PromQL endpoint and its own Grafana scoped to its own data, while platform engineers keep an unfiltered view on the control plane cluster,
- compare memory requested with memory used per tenant and alert on it,
- measure what the shared stack saves and know where this architecture stops working.

---

## Table of contents

1. [Prerequisites](#prerequisites)
2. [Why per-tenant metrics matter](#why-per-tenant-metrics-matter)
3. [Problem 1: Same pod, two views](#problem-1-same-pod-two-views)
4. [How tenant clusters sync resources onto the control plane cluster](#how-tenant-clusters-sync-resources-onto-the-control-plane-cluster)
5. [How to teach Prometheus to speak what the tenant sees](#how-to-teach-prometheus-to-speak-what-the-tenant-sees)
6. [Problem 2: How to lock each tenant behind its own door](#problem-2-how-to-lock-each-tenant-behind-its-own-door)
7. [How to build the lab](#how-to-build-the-lab)
8. [Requested vs used, per tenant](#requested-vs-used-per-tenant)
9. [How to scope each tenant's dashboard to its own data](#how-to-scope-each-tenants-dashboard-to-its-own-data)
10. [Alerts that reach the right team](#alerts-that-reach-the-right-team)
11. [How to verify the setup](#how-to-verify-the-setup)
12. [Ephemeral tenant clusters, automation, and cost](#ephemeral-tenant-clusters-automation-and-cost)
13. [Common issues and how to solve them](#common-issues-and-how-to-solve-them)
14. [When you outgrow this](#when-you-outgrow-this)
15. [Conclusion](#conclusion)

---

## Prerequisites

You need a laptop with Docker and the tools below, at the versions the lab was tested with. Other versions may work, though I didn't test them.

| Component                                             | Version                                       |
| ----------------------------------------------------- | --------------------------------------------- |
| vCluster CLI                                          | 0.36.1                                        |
| Kubernetes (control plane cluster)                    | v1.35.0                                       |
| Kubernetes (tenant clusters, vCluster default)        | v1.36.0                                       |
| Cilium                                                | 1.20.5                                        |
| kube-prometheus-stack chart                           | 92.9.0 (Prometheus Operator v0.94.1)          |
| kube-state-metrics                                    | 2.20.0                                        |
| prom-label-proxy                                      | v0.11.0                                       |
| Grafana                                               | 12.0.2                                        |
| Helm                                                  | 4.2.0                                         |
| kubectl                                               | 1.35.0                                        |
| Docker                                                | 29.4.0                                        |
| Python 3                                              | 3.13 (only used by `verify.sh` to parse JSON) |

You should know basic Kubernetes objects and how vCluster separates a control plane cluster from tenant clusters.

**Scope (Shared Nodes only):** This architecture applies to vCluster's **Shared Nodes** model, where tenant pods are synced into namespaces on the control plane cluster and scheduled onto its worker nodes. That fits trusted internal teams, CI runs, and preview environments. With **Private Nodes** (typically used for strict external tenancy), tenant workloads run on dedicated worker nodes with their own kubelets and never appear in the control plane cluster's cAdvisor or kube-state-metrics.

**Note on terminology:** vCluster's documentation calls the underlying Kubernetes cluster the **control plane cluster** and each virtual cluster a **tenant cluster**. Configuration keys like `fromHost` and the `host_pod` and `host_namespace` labels in this lab use `host` for that same underlying cluster.

The code lives in the companion repo. Every command below is wrapped in `setup.sh` and `verify.sh`, so you can follow along step by step or run them directly.

---

## Why per-tenant metrics matter

vCluster virtualizes Kubernetes control planes. The lab we are building runs one control plane cluster and three tenant clusters (`team-a`, `team-b`, and `team-c`).

When teams get their own tenant clusters, the obvious first instinct is to install a Prometheus stack inside each one. It feels clean: one Prometheus per team, dashboards per team, no shared state. Three things push back against that model in practice.

First, **isolation and permissions**. Container usage metrics come from cAdvisor on the kubelet, which belongs to the control plane cluster. When I installed a standard Prometheus inside `team-a` to test the per-tenant model, every cAdvisor scrape failed out of the box with `403 Forbidden`:

```text
nodes "obs-host" is forbidden: User "system:serviceaccount:vc-team-a:vc-team-a"
cannot get resource "nodes/proxy" in API group "" at the cluster scope
```

Even with vCluster's kubelet proxy (`networking.advanced.proxyKubelets`), making that scrape work requires granting each tenant cluster's ServiceAccount `get` on `nodes/proxy` at the cluster scope on the control plane cluster (`rbac.clusterRole.extraRules`). Scraping once from the control plane cluster avoids handing out that permission to every tenant.

Second, **ephemeral lifecycle**. Teams spin up tenant clusters for CI pipelines, pull-request previews, or short tests, and delete them hours later. Installing Prometheus and kube-state-metrics inside each temporary cluster wastes startup time, and deleting the cluster deletes its metric history unless you also wire up remote write in every single one.

Third, **operational sprawl**. Every new tenant stack is another Prometheus and kube-state-metrics pair to patch, watch, and size, whereas one shared stack on the control plane cluster scrapes every pod once.

Because pods created in a Shared Nodes tenant cluster actually run on the control plane cluster's nodes, one Prometheus on the control plane cluster can scrape all of them.

The catch appears as soon as you inspect what Prometheus stores. It records pod and namespace names translated by vCluster, under values the tenant teams have never seen. Every metric carries `pod` and `namespace` labels that a team does not recognize, so a dashboard built on raw series is useless to them.

Solving this properly splits into two problems:

1. Translate what the control plane cluster sees back into the `pod` and `namespace` labels each tenant expects, tagged with a `vcluster` tenant label.
2. Ensure each tenant can query only its own `vcluster` label value, both at the PromQL query layer and on the pod network.

By the end, the setup looks like this:

![Diagram: End-to-end architecture showing one Prometheus on the control plane cluster scraping cAdvisor and kube-state-metrics, relabeling metrics per tenant, serving each tenant cluster through its own prom-label-proxy, and routing alerts through Alertmanager.](images/final-lab.png)

---

## Problem 1: Same pod, two views

A synced pod has two identities: one inside the tenant cluster, and another on the control plane cluster.

A pod named `mypod` in namespace `mynamespace` inside tenant cluster `myvcluster` appears as `mypod` to the tenant, and as `mypod-x-mynamespace-x-myvcluster` on the control plane cluster. vCluster rewrites the name so pods from different namespaces inside the tenant cluster can coexist without collisions inside a single namespace on the control plane cluster.

The syncer also stamps Kubernetes metadata onto the synced pod: identification labels (`vcluster.loft.sh/managed-by` and `vcluster.loft.sh/namespace`) and internal tracking annotations (`vcluster.loft.sh/name`, `vcluster.loft.sh/namespace`, `vcluster.loft.sh/object-name`, and `vcluster.loft.sh/object-namespace`) that store the original untruncated name and namespace.

Here are team A's pods as the team sees them (`showsync.sh` in the repo prints both views for any tenant):

```bash
vcluster connect team-a -n vc-team-a --driver helm --context vcluster-docker_obs-host -- \
  kubectl get pods -A
```

```text
NAMESPACE     NAME                                                            READY   STATUS
grafana       grafana-84dcb74c69-7k2hq                                        1/1     Running
kube-system   coredns-df8c87f55-7v8dl                                         1/1     Running
payments      checkout-api-79795d4794-nkvs6                                   1/1     Running
payments      reconciliation-batch-worker-with-a-very-long-descriptive-name   1/1     Running
```

And the same pods as platform engineers see them on the control plane cluster:

```bash
kubectl --context vcluster-docker_obs-host -n vc-team-a get pods \
  -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,NODE:.spec.nodeName
```

```text
NAME                                                              STATUS    NODE
checkout-api-79795d4794-nkvs6-x-payments-x-team-a                 Running   worker-1
coredns-df8c87f55-7v8dl-x-kube-system-x-team-a                    Running   obs-host
grafana-84dcb74c69-7k2hq-x-grafana-x-team-a                       Running   worker-2
reconciliation-batch-worker-with-a-very-long-descrip-884e96ac62   Running   worker-1
team-a-0                                                          Running   obs-host
```

Each tenant cluster maps to one namespace on the control plane cluster, here `vc-team-a`. Inside the tenant cluster, team A has three namespaces with pods (`payments`, `grafana`, `kube-system`), while on the control plane cluster all of those pods sit side by side in `vc-team-a`. The extra pod, `team-a-0`, is the tenant cluster's own control plane.

![Diagram: Side-by-side comparison of namespaces and pod names inside tenant cluster team-a versus the translated pods inside vc-team-a on the control plane cluster.](images/inside-outside-vcluster.png)

Now look at higher-level controllers. Team A has a Deployment called `checkout-api`. Ask the control plane cluster for Deployments in `vc-team-a`:

```bash
kubectl --context vcluster-docker_obs-host -n vc-team-a get deploy
```

```text
No resources found in vc-team-a namespace.
```

The Deployment does not exist on the control plane cluster. Only the Pod does.

### What lives where

| Object             | Tenant cluster sees                       | Control plane cluster sees                                  |
| ------------------ | ----------------------------------------- | ----------------------------------------------------------- |
| Namespace          | `payments`, `grafana`, `kube-system`, ... | one per tenant cluster: `vc-team-a` holds all of team A's   |
| Pod                | `checkout-api-79795d4794-nkvs6`           | `checkout-api-79795d4794-nkvs6-x-payments-x-team-a`         |
| Deployment         | yes                                       | no                                                          |
| Service            | `grafana`, ClusterIP `10.104.206.84`      | `grafana-x-grafana-x-team-a`, same ClusterIP                |
| ConfigMap          | `kube-root-ca.crt` in each namespace      | `kube-root-ca.crt-x-payments-x-team-a`, and so on           |
| Kubernetes version | v1.36.0                                   | v1.35.0                                                     |

Look at the last row: the tenant API server runs Kubernetes v1.36.0 while the control plane cluster runs v1.35.0. Note that pod-spec fields introduced after the worker node's v1.35.0 kubelet will not be honored at runtime, because the underlying kubelet still executes the container. Syncing also works in reverse, which you'll use shortly to replicate a proxy Service into each tenant cluster.

---

## How tenant clusters sync resources onto the control plane cluster

A tenant cluster is not a namespace with RBAC templates. It runs its own API server and backing store inside the `team-a-0` pod on the control plane cluster. When a developer runs `kubectl apply`, they talk to that tenant API server, and objects like Deployments, Namespaces, and RoleBindings stay inside its data store.

Because a virtual control plane has no nodes of its own, vCluster's syncer copies down only the low-level resources that require execution or networking on the control plane cluster (primarily Pods, Services, and mounted Secrets or ConfigMaps) and leaves higher-level controllers where they are.

![Diagram: A Deployment and Pod inside the team-a API server, synced to namespace vc-team-a on the control plane cluster as checkout-api-79795d4794-nkvs6-x-payments-x-team-a, where the kubelet and cAdvisor on worker-1 run it and sync status back.](images/vcluster-sync-flow.png)

### The sync flow

1. A team creates a Deployment inside its tenant cluster. It is stored only in the tenant's API server.
2. Inside the tenant cluster, the Deployment's ReplicaSet creates a Pod object.
3. The syncer copies that Pod into namespace `vc-team-a` on the control plane cluster under a translated name.
4. The control plane cluster's scheduler places the Pod on a worker node, and that node's kubelet runs it.
5. Pod status flows back up through the syncer, so the tenant sees `Running` inside its own cluster.

### Why this matters for metrics

Inside its tenant cluster, team A expects to query `pod="checkout-api-79795d4794-nkvs6"` in `namespace="payments"`, not `checkout-api-79795d4794-nkvs6-x-payments-x-team-a` in `vc-team-a`.

Three consequences shape the rest of the setup:

- **Synced pods are ordinary pods on the control plane cluster.** One cAdvisor per node and one kube-state-metrics deployment see every tenant's pods in a single scrape.
- **Names are deterministically translated.** Relabeling at ingestion time can restore the tenant's `pod` and `namespace` labels while preserving the physical coordinates for platform engineers.
- **Tenant API servers do not hold cluster-wide credentials.** We only expose a narrow, per-tenant query proxy back into each tenant cluster.

### When the translated name exceeds 63 characters

Kubernetes allows Pod names (`DNS1123Subdomain`) up to 253 characters, whereas Services and labels are capped at 63 characters. Rather than applying different limits per kind, vCluster's translator (`SafeConcatName`) enforces a uniform **63-character cap** on every rewritten name: when `<pod>-x-<namespace>-x-<vcluster>` exceeds 63 characters, vCluster keeps the first 52 characters, appends `-`, and adds the first 10 hex characters of the full string's SHA-256 digest.

In the lab, `reconciliation-batch-worker-with-a-very-long-descriptive-name` became:

```text
reconciliation-batch-worker-with-a-very-long-descrip-884e96ac62
```

That 63-character string no longer contains `-x-payments-x-team-a`. In the next section, our relabeling rules assign the right `vcluster` label to these shortened pods from the platform-owned `vc-<tenant>` namespace so usage-over-request ratios and alerts still include them, while preventing `-x-` split rules from corrupting their labels. Their `pod` and `namespace` labels remain as the translated values (`reconciliation-...-884e96ac62` and `vc-team-a`); restoring the original untruncated names requires joining `kube_pod_annotations` via kube-state-metrics' `--metric-annotations-allowlist` on `vcluster.loft.sh/object-name` and `vcluster.loft.sh/object-namespace`, which this lab leaves out.

---

## How to teach Prometheus to speak what the tenant sees

When Prometheus scrapes the control plane cluster, raw metrics for team A's `checkout-api` arrive with:

```text
pod = checkout-api-79795d4794-nkvs6-x-payments-x-team-a
namespace = vc-team-a
```

Team A recognizes neither value. Rewriting labels at ingestion (`metricRelabelings`) turns those labels into:

```text
pod = checkout-api-79795d4794-nkvs6
namespace = payments
vcluster = team-a
host_pod = checkout-api-79795d4794-nkvs6-x-payments-x-team-a
host_namespace = vc-team-a
```

Two metric sources participate in "requested versus used", and they answer different questions:

- **cAdvisor** (served by each kubelet at `/metrics/cadvisor`) reports actual container usage, such as `container_memory_working_set_bytes`.
- **kube-state-metrics (KSM)** reports declared Kubernetes state, such as `kube_pod_container_resource_requests`.

Dividing usage by requests requires matching labels on both sides. If you relabel only cAdvisor, the join against KSM returns nothing.

A subtle security detail matters here: **never parse the security-critical `vcluster` label from the pod name**. If a tenant cluster were named `team-x-ray`, a greedy `.+-x-.+-x-(.+)` rule on the pod name would extract `ray` (risking a cross-tenant collision if another tenant is named `ray`). Worse, if a >63-character pod name contained `-x-` inside its 52-character truncated prefix, running `-x-` split rules after a hash fallback would overwrite labels with garbage.

Instead, enforce two platform naming conventions:

1. Every tenant cluster runs in a namespace named `vc-<tenant>` on the control plane cluster.
2. Tenant cluster names never contain `-x-` (vCluster's unescaped separator).

With those conventions in place, derive `vcluster` **only** from `vc-<tenant>`, flag hashed names first so `-x-` splitting skips them, and exclude non-synced pods like `team-a-0`:

```yaml
x-vcluster-relabelings: &vclusterRelabelings
  # 1. Flag synced pods shortened by vCluster's SafeConcatName (51-52 chars + "-" + 10 hex chars).
  - &vcMarkHashed
    sourceLabels: [namespace, pod]
    regex: vc-.+;.{51,52}-[0-9a-f]{10}
    targetLabel: __tmp_hashed
    replacement: "true"
  # 2. Derive vcluster strictly from vc-<tenant> for synced pods (keeps team-a-0 excluded).
  - &vcSetTenant
    sourceLabels: [namespace, pod, __tmp_hashed]
    regex: vc-(.+);(.+-x-.+-x-.+;|.+;true)
    targetLabel: vcluster
    replacement: $1
  # 3. Keep physical coordinates on synced tenant pods for platform engineers.
  - &vcKeepHostPod
    sourceLabels: [vcluster, pod]
    regex: .+;(.+)
    targetLabel: host_pod
    replacement: $1
  - &vcKeepHostNamespace
    sourceLabels: [vcluster, namespace]
    regex: .+;(.+)
    targetLabel: host_namespace
    replacement: $1
  # 4. Restore tenant namespace and pod labels only on unhashed synced pods.
  - &vcSplitNamespace
    sourceLabels: [vcluster, __tmp_hashed, pod]
    regex: .+;;.+-x-(.+)-x-.+
    targetLabel: namespace
    replacement: $1
  - &vcSplitPod
    sourceLabels: [vcluster, __tmp_hashed, pod]
    regex: .+;;(.+)-x-.+-x-.+
    targetLabel: pod
    replacement: $1
  # 5. Remove temporary marker (metric_relabel_configs does not auto-drop __tmp_* labels).
  - &vcDropTmp
    regex: __tmp_hashed
    action: labeldrop
```

**Note:** Order matters, and two Helm details are worth watching. First, `host_pod` and `host_namespace` must be copied before `pod` and `namespace` are overwritten, and `__tmp_hashed` needs an explicit `labeldrop` because Prometheus only auto-removes `__*` labels after target `relabel_configs`, not `metric_relabel_configs`. Second, setting `kubelet.serviceMonitor.cAdvisorMetricRelabelings` in `kube-prometheus-stack` replaces the chart's built-in drop rules for high-cardinality `container_*` series. `prom-values.yaml` in the companion repo keeps those six default `drop` rules ahead of the `*vc...` anchors so you don't ingest unnecessary series.

---

## Problem 2: How to lock each tenant behind its own door

Clean labels solve readability, not isolation. If you expose the Prometheus Service directly to every tenant cluster, any tenant can query another team's metrics or hit Prometheus's status and admin endpoints. (That is only acceptable in organizations where all internal metrics are intentionally open.)

To enforce per-tenant read isolation, you need two layers working together: **query rewriting** with `prom-label-proxy` and **pod-network isolation** with `NetworkPolicy`.

### Enforce the tenant label at the query layer

`prom-label-proxy` sits in front of Prometheus and rewrites every incoming PromQL expression and metadata selector so it matches only a specific label value. Rather than reading the tenant name from a client-supplied header or query parameter (which a tenant pod could forge), pin `--label=vcluster` and `--label-value=<tenant>` on a dedicated proxy Deployment per tenant.

For `team-a`:

```yaml
containers:
  - name: proxy
    image: quay.io/prometheuscommunity/prom-label-proxy:v0.11.0
    args:
      - --insecure-listen-address=0.0.0.0:8080
      - --upstream=http://kube-prom-kube-prometheus-prometheus.monitoring.svc:9090
      - --label=vcluster
      - --label-value=team-a
      - --error-on-replace
      - --enable-label-apis
```

`team-b` and `team-c` run identical Deployments with `--label-value=team-b` and `--label-value=team-c`.

- `--label=vcluster` and `--label-value=team-a` hardcode the tenant identity at the proxy.
- `--error-on-replace` returns HTTP `400` on query endpoints when a client explicitly asks for a conflicting matcher such as `vcluster="team-b"` instead of silently rewriting it.
- `--enable-label-apis` proxies `/api/v1/labels` and `/api/v1/label/<name>/values` (used by Grafana template variables) with the same tenant matcher injected.

When a pod in `team-a` sends:

```promql
container_memory_working_set_bytes{namespace="payments",container="app"}
```

`prom-proxy-team-a` rewrites it to:

```promql
container_memory_working_set_bytes{namespace="payments",container="app",vcluster="team-a"}
```

before forwarding it to Prometheus.

This also solves namespace collisions across teams. Teams rolling out services with Argo CD often use identical namespace names across clusters. In the lab, all three tenants run workloads in `payments` (`checkout-api`, `fraud-engine`, and `ledger-api`). Without `vcluster="team-a"`, querying `{namespace="payments"}` on the control plane cluster returns all three teams mixed together.

Next, map each proxy Service from `monitoring` into its owning tenant cluster using `networking.replicateServices.fromHost` in vCluster 0.36.1:

```yaml
networking:
  replicateServices:
    fromHost:
      - from: monitoring/prom-proxy-team-a
        to: default/tenant-metrics
```

Inside every tenant cluster, workloads and dashboards call the same in-cluster URL, `http://tenant-metrics.default.svc:8080`, and reach only their own proxy.

![Diagram: A PromQL query from a pod in tenant cluster team-a passes through the replicated tenant-metrics service to prom-proxy-team-a, which injects vcluster="team-a" before forwarding to Prometheus.](images/proxy-flow.png)

### Lock the pod network with NetworkPolicies

On Shared Nodes, synced tenant pods share the control plane cluster's pod network. `prom-label-proxy` has no authentication of its own, so without network policies a pod in `vc-team-a` could bypass its replicated Service and connect directly to Prometheus's PodIP or ClusterIP on `:9090`, `prom-proxy-team-b`'s ClusterIP on `:8080`, `kube-state-metrics` on `:8080`, or `grafana-host` on `:3000`.

`networkpolicies.yaml` in the repo closes that path by applying default-deny ingress in `monitoring`, allowing internal `monitoring`-to-`monitoring` traffic (plus `:10250` on the Prometheus Operator admission webhook), and allowing TCP `8080` to each `prom-proxy-team-<x>` pod only from namespace `vc-team-<x>`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: monitoring
spec:
  podSelector: {}
  policyTypes:
    - Ingress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-monitoring-internal
  namespace: monitoring
spec:
  podSelector: {}
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector: {}
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-operator-webhook
  namespace: monitoring
spec:
  podSelector:
    matchLabels:
      app: kube-prometheus-stack-operator
  policyTypes:
    - Ingress
  ingress:
    - ports:
        - protocol: TCP
          port: 10250
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-prom-proxy-team-a
  namespace: monitoring
spec:
  podSelector:
    matchLabels:
      app: prom-proxy-team-a
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: vc-team-a
      ports:
        - protocol: TCP
          port: 8080
```

Because the control plane cluster runs **Cilium** as its CNI, these `NetworkPolicy` objects are enforced in eBPF on the worker nodes where the synced tenant pods run. (If you also want general pod-to-pod isolation between tenant namespaces outside `monitoring`, enable `policies.networkPolicy.enabled: true` in each tenant's `vcluster.yaml`.)

---

## How to build the lab

### The end-to-end flow

1. Prometheus on the control plane cluster scrapes cAdvisor and kube-state-metrics once, and relabeling derives `vcluster` from `vc-<tenant>` while restoring `pod` and `namespace`.
2. Recording rules precompute memory and CPU usage-over-request ratios per `(vcluster, namespace, pod)`.
3. A pod or Grafana instance inside a tenant cluster queries `http://tenant-metrics.default.svc:8080`, the replicated Service for that tenant's proxy.
4. `prom-label-proxy` enforces `vcluster="team-a"` on the query, while Cilium enforces `NetworkPolicy` on the pod network to drop direct traffic to Prometheus or other tenants' proxies.
5. When a pod exceeds 90% of its memory request, Alertmanager routes the alert by its `vcluster` label to the owning team's receiver.

### Create the control plane cluster and install Cilium

vCluster's Docker driver installs Flannel by default, and Flannel does not enforce `NetworkPolicy`. `vcluster.yaml` disables both Flannel and `kube-proxy` so Cilium handles pod networking, eBPF service routing, and `NetworkPolicy` enforcement:

```yaml
experimental:
  docker:
    nodes:
      - name: worker-1
      - name: worker-2
deploy:
  kubeProxy:
    enabled: false
  cni:
    flannel:
      enabled: false
controlPlane:
  distro:
    k8s:
      version: "v1.35.0"
```

Create `obs-host` and install Cilium pointed directly at the control plane cluster's API server IP and port:

```bash
vcluster create obs-host --driver docker -f vcluster.yaml

API_IP=$(kubectl --context vcluster-docker_obs-host -n default get endpoints kubernetes -o jsonpath='{.subsets[0].addresses[0].ip}')
API_PORT=$(kubectl --context vcluster-docker_obs-host -n default get endpoints kubernetes -o jsonpath='{.subsets[0].ports[0].port}')

helm repo add cilium https://helm.cilium.io/
helm upgrade --install cilium cilium/cilium \
  --version 1.20.5 --kube-context vcluster-docker_obs-host -n kube-system \
  --set kubeProxyReplacement=true \
  --set "k8sServiceHost=${API_IP}" \
  --set "k8sServicePort=${API_PORT}" \
  --set ipam.mode=kubernetes \
  --set operator.replicas=1 \
  --set envoy.enabled=false
kubectl --context vcluster-docker_obs-host -n kube-system rollout status ds/cilium --timeout=180s
```

**Note:** Every command in the lab passes `--context vcluster-docker_obs-host` explicitly so nothing ever touches another cluster in your kubeconfig.

### Install the monitoring stack

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm upgrade --install kube-prom prometheus-community/kube-prometheus-stack \
  --version 92.9.0 --kube-context vcluster-docker_obs-host -n monitoring --create-namespace \
  -f prom-values.yaml --wait
```

### Create the tenant clusters

```bash
kubectl --context vcluster-docker_obs-host apply -f proxy/
kubectl --context vcluster-docker_obs-host apply -f networkpolicies.yaml

for t in team-a team-b team-c; do
  vcluster create $t -n vc-$t --driver helm --context vcluster-docker_obs-host \
    -f tenants/vcluster-$t.yaml --connect=false
done
```

`./setup.sh` runs all of the above, deploys sample `payments` workloads, installs per-tenant and platform Grafana instances, and is idempotent if re-run.

---

## Requested vs used, per tenant

After a couple of scrape intervals, query Prometheus on the control plane cluster for `payments` workloads:

```promql
container_memory_working_set_bytes{namespace="payments", container="app"}
```

For team A, the series carries both tenant-facing and platform-facing labels:

```text
{'pod': 'checkout-api-79795d4794-nkvs6', 'namespace': 'payments', 'vcluster': 'team-a',
 'host_pod': 'checkout-api-79795d4794-nkvs6-x-payments-x-team-a', 'host_namespace': 'vc-team-a'}
```

`kube_pod_container_resource_requests` carries the exact same `(vcluster, namespace, pod)` tuple, so recording rules in `rules/tenant-rules.yaml` can join them once for both dashboards and alerts:

```yaml
- record: vcluster:pod_memory_usage_bytes
  expr: sum by (vcluster, namespace, pod) (container_memory_working_set_bytes{metrics_path="/metrics/cadvisor", container!="", container!="POD", vcluster!=""})
- record: vcluster:pod_memory_requests_bytes
  expr: sum by (vcluster, namespace, pod) (kube_pod_container_resource_requests{resource="memory", vcluster!=""})
- record: vcluster:pod_memory_usage_over_request:ratio
  expr: vcluster:pod_memory_usage_bytes / vcluster:pod_memory_requests_bytes
```

The lab assigns each tenant workload a different memory request: `3Mi` for team A, `64Mi` for team B, and `32Mi` for team C. Querying `vcluster:pod_memory_usage_over_request:ratio{namespace="payments"}` returns:

```text
team-a checkout-api-79795d4794-nkvs6   usage/request = 2.40
team-b fraud-engine-b7d4bbbcc-d5ql4    usage/request = 0.11
team-c ledger-api-7666746577-tkss2     usage/request = 0.22
```

Team A uses 2.4x what it requested (an eviction and OOM risk). Team B uses 11% of its request (a right-sizing candidate). Neither insight is visible from `kubectl top` alone.

---

## How to scope each tenant's dashboard to its own data

Most teams want Grafana, which raises an architectural question: where should Grafana run?

A single shared Grafana pointed directly at the unfiltered Prometheus only works in organizations where metrics are open to all engineers. When tenants must be isolated, a dashboard template variable like `vcluster="team-a"` is not a security boundary: any user with Explore access or Editor permissions can remove the filter and read every tenant's series. Fine-grained [data source permissions](https://grafana.com/docs/grafana/latest/administration/data-source-management/#data-source-permissions) require Grafana Enterprise, and managing separate Grafana Organizations + per-org proxy datasources in open-source Grafana adds state to synchronize.

The lab instead runs a lightweight Grafana inside each tenant cluster and provisions `http://tenant-metrics.default.svc:8080` as its datasource:

```yaml
datasources:
  - name: Tenant Metrics
    uid: tenant-prom
    type: prometheus
    access: proxy
    url: http://tenant-metrics.default.svc:8080
    isDefault: true
    editable: false
```

Here the two isolation layers reinforce each other: every query through `tenant-metrics` has `vcluster="team-a"` enforced by `prom-label-proxy`, and with `NetworkPolicy` enforced on `monitoring`, even a tenant Grafana admin who adds a new datasource pointing at a raw IP cannot reach Prometheus `:9090` or another team's proxy.

The provisioned dashboard (`dashboards/tenant-resources.json`) renders three panels from the recording rules: memory working set per pod, memory requested per pod, and a used-over-requested gauge that turns orange at `0.9` and red at `1.2`. Its `namespace` dropdown populates via `prom-label-proxy`'s label APIs, scoped to `team-a`.

Open team A's Grafana with:

```bash
vcluster connect team-a -n vc-team-a --driver helm --context vcluster-docker_obs-host -- \
  kubectl port-forward -n grafana svc/grafana 3000:3000
# open http://localhost:3000, user admin, password admin
```

![Screenshot: Team A's Grafana dashboard showing memory used, memory requested, and the used-over-requested ratio scoped to vcluster="team-a".](images/grafana-teama.png)

**Note:** The lab sets `GF_SECURITY_ADMIN_PASSWORD=admin` for quick local login. Use a Kubernetes Secret and your SSO provider in real environments.

`verify.sh` queries each tenant's Grafana API from inside that tenant cluster to confirm its datasource only sees its own `vcluster` value:

```text
PASS  team-a Grafana datasource is healthy  ["status":"OK"]
PASS  team-a Grafana lists only its own tenant  [{"status":"success","data":["team-a"]}]
PASS  team-a dashboard is provisioned  [200]
```

Sending a query for `vcluster="team-b"` through team A's Grafana Explore view triggers `prom-label-proxy`'s `--error-on-replace` check and fails with HTTP `400`:

![Screenshot: Team A's Grafana Explore view returning a 400 conflicting-matcher error from prom-label-proxy when querying vcluster="team-b".](images/grafana-block.png)

The trade-off is running one Grafana pod per tenant cluster (~150-170 MiB working set each), plus separate ingress hostnames (for example `grafana.team-a.example.com`) if exposed externally. For ephemeral CI tenant clusters, skip per-tenant Grafana altogether and query history from a single platform Grafana or per-tenant datasources on the control plane cluster.

---

## Alerts that reach the right team

One alert rule in `rules/tenant-rules.yaml` fires when a pod stays above 90% of its memory request for one minute:

```yaml
- alert: TenantPodMemoryAboveRequest
  expr: vcluster:pod_memory_usage_over_request:ratio > 0.9
  for: 1m
  labels:
    severity: warning
```

Because every series carries `vcluster`, Alertmanager routing in `prom-values.yaml` dispatches each alert to its owning team:

```yaml
route:
  receiver: platform
  group_by: [alertname, vcluster]
  group_wait: 10s
  group_interval: 30s
  repeat_interval: 5m
  routes:
    - matchers: ['vcluster="team-a"']
      receiver: team-a
    - matchers: ['vcluster="team-b"']
      receiver: team-b
    - matchers: ['vcluster="team-c"']
      receiver: team-c
receivers:
  - name: platform
  - name: team-a
    webhook_configs:
      - url: http://alert-sink.monitoring.svc:8080/team-a
  - name: team-b
    webhook_configs:
      - url: http://alert-sink.monitoring.svc:8080/team-b
  - name: team-c
    webhook_configs:
      - url: http://alert-sink.monitoring.svc:8080/team-c
```

The lab uses a lightweight HTTP echo server (`alert-sink`) so you can verify deliveries locally; in production, swap `webhook_configs` for each team's `slack_configs`, PagerDuty, or Alertmanager receiver integration.

Inspecting `alert-sink` logs shows the alert firing for `team-a` while `team-b` and `team-c` remain quiet:

```bash
kubectl --context vcluster-docker_obs-host -n monitoring logs -f deploy/alert-sink
```

```json
{
    "path": "/team-a",
    "method": "POST",
    "json": {
        "receiver": "team-a",
        "status": "firing",
        "alerts": [
            {
                "status": "firing",
                "labels": {
                    "alertname": "TenantPodMemoryAboveRequest",
                    "namespace": "payments",
                    "pod": "checkout-api-79795d4794-nkvs6",
                    "prometheus": "monitoring/kube-prom-kube-prometheus-prometheus",
                    "severity": "warning",
                    "vcluster": "team-a"
                },
                "annotations": {
                    "summary": "payments/checkout-api-79795d4794-nkvs6 uses 241.8% of its memory request"
                },
                "startsAt": "2026-10-22T08:00:28.505Z",
                "endsAt": "0001-01-01T00:00:00Z",
                "generatorURL": "http://kube-prom-kube-prometheus-prometheus.monitoring:9090/graph?g0.expr=vcluster%3Apod_memory_usage_over_request%3Aratio+%3E+0.9&g0.tab=1",
                "fingerprint": "0c48f315495bdda8"
            }
        ]
    }
}
```

**Note:** Alerting rules remain platform-owned in this lab. Allowing tenants to author arbitrary `PrometheusRule` expressions requires rule-scoping validation (for instance via admission policies or `promtool`/VictoriaMetrics `vmalert` per-tenant rule namespaces), since an unscoped rule evaluated on the central Prometheus could read other tenants' series.

---

## How to verify the setup

`verify.sh` launches an ephemeral curl pod inside `team-a` and probes `http://tenant-metrics.default.svc:8080` as well as raw pod-network IPs across query, metadata, federation, admin, and network paths:

| Attempt from inside `team-a`                                       | Result                                                 |
| ------------------------------------------------------------------ | ------------------------------------------------------ |
| `/api/v1/query` for `payments` pods                                | Only `vcluster="team-a"` series returned               |
| `/api/v1/query` with `{vcluster="team-b"}`                         | HTTP `400` (`--error-on-replace` conflict)             |
| `/api/v1/query` with `?vcluster=team-b` URL parameter              | Parameter ignored, only `team-a` series returned       |
| `/api/v1/query` with `X-Vcluster: team-b` HTTP header              | Header ignored, only `team-a` series returned          |
| `/api/v1/series?match[]={vcluster="team-b"}`                       | `{"status":"success","data":[]}`                       |
| `/api/v1/label/vcluster/values`                                    | `{"status":"success","data":["team-a"]}`               |
| `/federate?match[]={vcluster="team-b"}`                            | Empty body (`0` bytes)                                 |
| `/api/v1/status/config`                                            | HTTP `404` (not exposed by proxy)                      |
| `POST /api/v1/admin/tsdb/delete_series?match[]={vcluster="team-a"}`| HTTP `404` (not exposed by proxy)                      |
| Direct request to Prometheus PodIP `:9090`                         | Blocked by Cilium (connection timed out, HTTP `000`)   |
| Direct request to `prom-proxy-team-b` ClusterIP `:8080`            | Blocked by Cilium (connection timed out, HTTP `000`)   |

**Why rows 5 and 7 return empty instead of HTTP `400`:** In `prom-label-proxy` v0.11.0, `--error-on-replace` applies to PromQL AST rewriting on `/api/v1/query*`, whereas metadata and federation endpoints (`/api/v1/series`, `/federate`) append `vcluster="team-a"` to the `match[]` selector (`{vcluster="team-b",vcluster="team-a"}`), which matches zero series ([prom-label-proxy#162](https://github.com/prometheus-community/prom-label-proxy/issues/162)). Both fail closed.

### Platform engineers' view

Platform engineers still need cross-tenant visibility on the control plane cluster. `setup.sh` deploys a separate `grafana-host` instance in `monitoring` pointed directly at the unfiltered Prometheus (protected at the network layer by `default-deny-ingress` and intended strictly for platform SSO/RBAC users):

```bash
kubectl --context vcluster-docker_obs-host -n monitoring port-forward svc/grafana-host 3000:3000
```

![Screenshot: Platform engineers' Grafana dashboard on the control plane cluster displaying memory usage and request ratios across team-a, team-b, and team-c.](images/grafana-pe.png)

---

## Ephemeral tenant clusters, automation, and cost

### Clusters that come and go need zero in-cluster setup

For ephemeral CI and preview tenant clusters, the biggest win is lifecycle simplicity rather than RAM:

```text
Prometheus per tenant cluster                   One shared Prometheus
---------------------------------------------   ----------------------------------------
cluster created, install Prometheus and KSM     cluster created, app starts, already scraped
grant host nodes/proxy, wait for first scrape   metrics queryable after one scrape interval
app runs                                        app runs
cluster deleted, its metrics vanish             cluster deleted, history remains queryable
```

When a CI run fails overnight and tears down its tenant cluster, its pod metrics remain in the control plane cluster's Prometheus for post-mortem inspection without configuring remote write per cluster.

### Automating the proxy, service replication, and alert route

For dynamic tenant clusters, three pieces need to appear and disappear automatically with each tenant:

1. **`networking.replicateServices.fromHost` inside the tenant cluster's Helm values** (pointing `monitoring/prom-proxy-<tenant>` to `default/tenant-metrics`), which fits naturally into a shared Helm template or vCluster Platform template.
2. **`prom-proxy-<tenant>` Deployment, Service, and `NetworkPolicy`** in `monitoring`.
3. **An `AlertmanagerConfig` resource** in `monitoring` routing `vcluster="<tenant>"` to that team's webhook or Slack channel.

A policy controller such as Kyverno can generate items 2 and 3 with `synchronize: true` whenever a namespace labeled by your platform provisioning pipeline (for example `platform.example.com/tenant: team-x` on namespace `vc-team-x`) is created, and garbage-collect them when the namespace is deleted. (Avoid relying on `vcluster.loft.sh/created`, which the vCluster CLI stamps on Helm releases rather than GitOps-created namespaces.)

```yaml
apiVersion: monitoring.coreos.com/v1alpha1
kind: AlertmanagerConfig
metadata:
  name: team-x
  namespace: monitoring
spec:
  route:
    receiver: team-x
    matchers:
      - name: vcluster
        value: team-x
  receivers:
    - name: team-x
      webhookConfigs:
        - url: http://alert-sink.monitoring.svc:8080/team-x
```

In `kube-prometheus-stack`, `alertmanagerConfigSelector: {}` already picks up `AlertmanagerConfig` objects in `monitoring`, **except** Prometheus Operator defaults to injecting a `namespace="monitoring"` matcher onto every `AlertmanagerConfig` route. Because our relabeled tenant metrics carry `namespace="payments"` rather than `monitoring`, disable that automatic namespace matcher on Alertmanager:

```yaml
alertmanager:
  alertmanagerSpec:
    alertmanagerConfigMatcherStrategy:
      type: None
```

**Note:** The lab creates its three tenants explicitly in `setup.sh` rather than installing Kyverno. Validate your Kyverno policy and `AlertmanagerConfig` API version against your operator version before relying on it in production.

### What does it save in memory?

To measure memory honestly, I installed a standalone Prometheus + kube-state-metrics stack inside each of the three tenant clusters (with `nodes/proxy` granted) and compared five-minute average container working set against the single stack on the control plane cluster:

|                                                       | Prometheus | KSM    | Proxies (3x) | Stack total | Head series   |
| ----------------------------------------------------- | ---------- | ------ | ------------ | ----------- | ------------- |
| Control plane cluster (one stack, all three tenants)  | 258 MiB    | 46 MiB | 21 MiB       | 325 MiB     | 45,555        |
| `team-a` stack                                        | 158 MiB    | 25 MiB | -            | 182 MiB     | 46,179        |
| `team-b` stack                                        | 146 MiB    | 25 MiB | -            | 171 MiB     | 44,955        |
| `team-c` stack                                        | 169 MiB    | 22 MiB | -            | 192 MiB     | 44,261        |
| Three separate tenant stacks                          |            |        |              | 545 MiB     | about 135,000 |

At three tiny tenants, the shared stack uses **325 MiB (including all three `prom-label-proxy` pods at ~7 MiB working set each; `32Mi` is only their scheduling request) against 545 MiB for three separate stacks (1.68x)**. Don't expect a tenfold drop at three tenants.

Why did each tiny tenant Prometheus hold ~45,000 head series and ~175 MiB? Because a default in-cluster Prometheus scrapes its own Kubernetes API server and etcd histograms (`apiserver_request_duration_seconds_bucket`, `etcd_request_duration_seconds_bucket`), plus its own KSM and kubelet targets. Repeating that base + control-plane scrape footprint (`B`, roughly 170 MiB per tenant stack in the lab) across `N` tenants is what drives the divergence as tenant count grows, whereas workload series (`N * W * b`) grow equally in both models:

```text
N  tenant clusters                   B  repeated per-tenant stack + control-plane series (~170 MiB in lab)
W  workload series per tenant        b  memory per active series (~4 KB)
p  one prom-label-proxy (~7 MiB measured working set)

Prometheus per tenant cluster   N * (B + W * b)
One shared Prometheus           F_host + N * W * b + N * p
```

With `F_host = 285 MiB`, `B = 170 MiB`, `W = 5,000`, `b = 4 KB`, and `p = 7 MiB` (illustrative model beyond `N = 3`, excluding optional per-tenant Grafana pods):

| Tenants | Prometheus per tenant | One shared Prometheus | Saved    |
| ------- | --------------------- | --------------------- | -------- |
| 3       | 0.6 GiB               | 0.4 GiB               | 0.2 GiB  |
| 10      | 1.9 GiB               | 0.5 GiB               | 1.4 GiB  |
| 50      | 9.3 GiB               | 1.6 GiB               | 7.7 GiB  |
| 200     | 37.1 GiB              | 5.5 GiB               | 31.6 GiB |

**Note:** This comparison is intentionally not like-for-like: the shared Prometheus in the lab does not scrape each tenant's virtual API server or etcd histograms, and these numbers reflect a single five-minute working-set window rather than long-term resident memory. At 200 tenants, a single Prometheus process holds well over a million series, which brings us to the scaling boundary below.

---

## Common issues and how to solve them

These are the sharpest issues that came up while building and testing the lab:

- **Every tenant receives alerts for control-plane pods like `team-a-0`.** Your namespace fallback rule is matching every pod in `vc-<tenant>`. Restrict `vcluster` labeling to pods matching either `.+-x-.+-x-.+` or the 63-character `SafeConcatName` hash pattern (`.{51,52}-[0-9a-f]{10}`).
- **Every tenant gets a memory alert for its own Grafana pod.** My initial `grafana.yaml.tpl` requested `128Mi` while Grafana used ~150-170 MiB, tripping `TenantPodMemoryAboveRequest` across all three tenants. Raise the memory request to `256Mi`.
- **The tenant cluster cannot resolve `tenant-metrics.default.svc`.** Check the `vcluster.yaml` schema for your version: `sync.fromHost.services` does not exist in vCluster 0.36.1; use `networking.replicateServices.fromHost`.
- **`AlertmanagerConfig` routes never match relabeled tenant alerts.** Set `alertmanager.alertmanagerSpec.alertmanagerConfigMatcherStrategy.type: None` so Prometheus Operator stops injecting `namespace="monitoring"` onto per-tenant routes.
- **Cilium pods stay stuck in `Init:0/6` on the Docker control plane cluster.** When `deploy.kubeProxy.enabled: false` is set, pods cannot resolve or route to `kubernetes.default.svc` before Cilium starts. Always pass the numeric API server IP and port from `kubectl get endpoints kubernetes -n default` via `k8sServiceHost` and `k8sServicePort`.
- **Direct pod-to-Prometheus requests succeed on your own cluster despite `networkpolicies.yaml`.** Confirm your cluster's CNI actually enforces `NetworkPolicy` (default Flannel does not; Cilium and Calico do).
- **`kubectl exec` or `port-forward` fails on Docker worker nodes after a laptop restart.** `vcluster-docker` worker containers can restart with swapped IPs (`worker-1` vs `worker-2`). Stop both containers, start `worker-1`, then start `worker-2` (`setup.sh` automates this check).

---

## When you outgrow this

A single Prometheus instance is a single point of failure with local-disk retention (six hours in this lab), no high availability, and shared memory across all tenants, so one runaway high-cardinality workload affects the whole server.

When you outgrow a single server, keep the single-scrape relabeling model and decouple storage:

- Run **Prometheus in agent mode** or **vmagent** on the control plane cluster with the exact same relabeling rules, and remote-write to **VictoriaMetrics**, **Thanos**, or **Grafana Mimir**.
- Replace `N` per-tenant `prom-label-proxy` deployments with **VictoriaMetrics `vmauth`** (or Mimir/Thanos tenant gateways), which inject `vcluster` matchers directly from per-tenant bearer tokens.
- Add **vmalert** (or Mimir ruler) for rule evaluation, since scrape-only agents do not evaluate recording or alerting rules locally.

Start with one Prometheus when your tenant count and retention needs fit comfortably on one control plane cluster, and move storage out of process when availability, cardinality, or multi-cluster views demand it.

---

## Conclusion

You now have a working, verifiable pattern for per-tenant metrics on Shared Nodes tenant clusters without running a Prometheus per team:

1. **A single scrape without host RBAC sprawl.** One Prometheus on the control plane cluster scrapes cAdvisor and kube-state-metrics once, without granting `nodes/proxy` to tenant control planes.
2. **Hardened label translation.** Relabeling derives `vcluster` strictly from the platform-owned `vc-<tenant>` namespace, restores `pod` and `namespace` on standard synced pods, preserves `host_pod` and `host_namespace`, and safely handles 63-character hashed names.
3. **Defense in depth per tenant.** One `prom-label-proxy` per tenant with a pinned `--label-value` replicated as `default/tenant-metrics`, backed by Cilium-enforced `NetworkPolicy` rules in `monitoring` and verified with eleven isolation checks.
4. **Requested versus used attribution.** Recording rules join cAdvisor working set with KSM resource requests so teams spot under-requested (`2.40x`) and over-requested (`0.11x`) workloads immediately.
5. **Scoped dashboards and targeted alerts.** Per-tenant Grafana instances pointed at `tenant-metrics`, platform-wide visibility via `grafana-host`, and Alertmanager routing keyed on `vcluster`.
6. **Zero-bootstrap metrics for ephemeral clusters.** Short-lived CI and preview tenant clusters emit metrics from their first scrape and keep their history after deletion.

To extend this setup, add the kube-state-metrics `vcluster.loft.sh/object-name` annotation join for 63-character hashed pod names, automate per-tenant proxies and `AlertmanagerConfig` objects with Kyverno, and run `./verify.sh` after every change.
