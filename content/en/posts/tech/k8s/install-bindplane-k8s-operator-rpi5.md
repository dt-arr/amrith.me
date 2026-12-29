---
title: "Kubernetes: Installing the Bindplane Kubernetes Operator on a Raspberry Pi 5"
description: "Connect a single-node Raspberry Pi 5 Kubernetes cluster to Bindplane Cloud using the Bindplane Kubernetes operator, deploy node, cluster and gateway OpenTelemetry collectors, and ship logs, metrics and traces to Dynatrace."
date: 2026-12-26T10:00:00+10:00
draft: true
image: images/bindplane-pi-k8s.svg
enableToc: true
enableTocContent: true
tocPosition: inner
author: amrith
tags:
- kubernetes
- Raspberry-Pi
- opentelemetry
- bindplane
categories:
- kubernetes
series:
- kubernetes
- Raspberry-Pi
---


# Installing the Bindplane Kubernetes Operator on a Raspberry Pi 5

Bindplane can now manage OpenTelemetry collectors on Kubernetes **from the Bindplane UI**. You connect a cluster once with a handful of `kubectl` commands. After that, you add collectors ("workloads"), change their pipelines and roll them out without touching YAML on the cluster again.

This is part one of a two-part series:

1. **This post:** install the Bindplane Kubernetes operator in the `bindplane` namespace, deploy a gateway, node and cluster collector, and send everything to Dynatrace.
2. **[Next post](/posts/tech/k8s/install-otel-demo-app-k8s/):** install the OpenTelemetry Demo in the `otel-demo` namespace, tuned for a Pi, and send its logs, metrics and traces through the Bindplane gateway.

Don't have Kubernetes on your Pi yet? Follow the [setup guide](/posts/tech/k8s/install-k8s-raspberrypi/) first.

{{< notice info >}}
At the time of writing, Bindplane's Kubernetes Clusters feature is in **beta**. If you don't see **Kubernetes Clusters** in your Bindplane settings menu, it is not enabled for your organisation yet.
{{< /notice >}}

## What we are building

```text
┌──────────────────────── Raspberry Pi 5 (8 GB) ────────────────────────┐
│                                                                        │
│  namespace: otel-demo          namespace: bindplane                    │
│  ┌──────────────────┐   OTLP   ┌─────────────────────────┐             │
│  │ OTel Demo apps   │────────▶ │ gateway collector       │──────┐      │
│  │ + demo collector │  :4317   │ (Bindplane managed)     │      │      │
│  └──────────────────┘          └─────────────────────────┘      │      │
│                                  ▲            ▲                 │      │
│                    node collector│            │cluster collector│      │
│                (pod logs, kubelet)            (k8s events, etc) │      │
│                                                                 │      │
│  opentelemetry-operator-system: OpenTelemetry Operator          │      │
│  cert-manager:                  cert-manager                    │      │
│  bindplane:                     OpAMP Bridge ◀──── OpAMP ───────┼──┐   │
└─────────────────────────────────────────────────────────────────┼──┼───┘
                                                                  ▼  │
                                                          Dynatrace  Bindplane Cloud
```

Under the hood, the Bindplane operator is made of three components:

| Component | Namespace | What it does |
|---|---|---|
| **cert-manager** | `cert-manager` | Issues certificates for the operator's admission webhooks |
| **OpenTelemetry Operator** (upstream) | `opentelemetry-operator-system` | Turns `OpenTelemetryCollector` resources into collector pods |
| **OpAMP Bridge** | `bindplane` | Connects out to Bindplane Cloud over OpAMP, receives the workloads you define in the UI, and applies them as `OpenTelemetryCollector` resources |

The cluster only makes **outbound** connections to Bindplane, so you don't need to open any ports on your home network.

## Prerequisites

### Cluster

The cluster used here is the single-node cluster from the [setup guide](/posts/tech/k8s/install-k8s-raspberrypi/):

```shell
kubectl get nodes -o wide
```

```shell
NAME             STATUS   ROLES           AGE   VERSION   INTERNAL-IP    EXTERNAL-IP   OS-IMAGE                         KERNEL-VERSION                 CONTAINER-RUNTIME
rp5-debian-k8s   Ready    control-plane   13h   v1.37.4   192.168.1.88   <none>        Debian GNU/Linux 12 (bookworm)   6.12.25+rpt-rpi-2712 (arm64)   containerd://1.6.20
```

You'll also need:

* `kubectl` v1.31 or newer, with cluster-admin rights. The operator creates CRDs, ClusterRoles and webhooks.
* Outbound internet access from the Pi to `github.com` and Bindplane Cloud.
* A [Bindplane Cloud](https://app.bindplane.com) account.
* A Dynatrace environment, for the destination.

### Install metrics-server

On a Pi, you want to see how much memory everything uses. A fresh kubeadm cluster has no Metrics API:

```shell
kubectl top node
error: Metrics API not available
```

Install metrics-server, and allow it to talk to the kubelet's self-signed certificate (fine for a home lab, not recommended in production):

```shell
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

kubectl -n kube-system patch deployment metrics-server --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'

kubectl -n kube-system rollout status deployment metrics-server
```

After a minute:

```shell
kubectl top node
```

```shell
NAME             CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)
rp5-debian-k8s   152m         3%       1775Mi          22%
```

```shell
kubectl top pods -A
```

```shell
NAMESPACE     NAME                                       CPU(cores)   MEMORY(bytes)
kube-system   calico-kube-controllers-846669895c-jmtkb   19m          46Mi
kube-system   calico-node-8bwx8                          23m          117Mi
kube-system   coredns-559f6c778d-bw4bq                   2m           41Mi
kube-system   coredns-559f6c778d-sk5dz                   2m           46Mi
kube-system   etcd-rp5-debian-k8s                        16m          85Mi
kube-system   kube-apiserver-rp5-debian-k8s              34m          389Mi
kube-system   kube-controller-manager-rp5-debian-k8s     7m           121Mi
kube-system   kube-proxy-g8nfh                           1m           57Mi
kube-system   kube-scheduler-rp5-debian-k8s              12m          66Mi
kube-system   metrics-server-79cbdf957d-mmk7m            2m           20Mi
```

A bare Kubernetes control plane uses about **1.8 GB (22%)** of the Pi's 8 GB. Keep this number in mind. We'll compare it at the end.

## Step 1: Create the cluster in Bindplane

1. In Bindplane, open the **Settings** menu (top right) and choose **Kubernetes Clusters**.
2. Click **Connect Cluster**.
3. **Cluster Name:** `amrith-home-k8s-in-raspberrypi-5`
4. Expand **Advanced** and check that the **Namespace** is `bindplane` (the default). **This can't be changed later.**
5. Click **Connect**, then **Show Install Instructions**.

{{< img src="/images/bindplane-k8s/connect-cluster.png" title="Connect Cluster" caption="The Connect Cluster dialog, with an example name. The hint underneath shows the lowercase resource name Bindplane will create." alt="Bindplane Connect Cluster dialog with Cluster Name and the Advanced Namespace field set to bindplane" >}}

The name you type is a display name. Bindplane converts it to lowercase for the resource name, as the hint under the field shows. This cluster is displayed as `Amrith-Home-k8s-in-RaspberryPi-5` and created as `amrith-home-k8s-in-raspberrypi-5`, and the lowercase form appears in every workload and configuration name later on.

Bindplane generates four commands. Two are generic (cert-manager and the OpenTelemetry Operator). Two are specific to your cluster (an RBAC grant and the OpAMP Bridge manifest, which contains your secret key). **Copy the commands from the UI.** The ones below are what the UI generated for this cluster at the time of writing.

{{< notice warning >}}
The OpAMP Bridge manifest contains your Bindplane **secret key** in a Kubernetes Secret named `bindplane-secrets`. The UI masks it on screen, but **Copy** and **Download** include it. Don't commit it to git or paste it into a blog post!
{{< /notice >}}

## Step 2: Install cert-manager

Skip this if cert-manager already runs in your cluster.

```shell
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.21.1/cert-manager.yaml && \
kubectl wait --for=condition=Available deployment --all -n cert-manager --timeout=300s && \
kubectl wait --for=jsonpath='{.webhooks[0].clientConfig.caBundle}' validatingwebhookconfiguration/cert-manager-webhook --timeout=300s
```

The second `wait` matters. The cert-manager webhook isn't ready the moment its Deployment reports `Available`. If you move on too early, the next steps fail with webhook errors.

{{< expand "cert-manager install output" >}}
```shell
namespace/cert-manager created
customresourcedefinition.apiextensions.k8s.io/challenges.acme.cert-manager.io created
customresourcedefinition.apiextensions.k8s.io/orders.acme.cert-manager.io created
customresourcedefinition.apiextensions.k8s.io/certificaterequests.cert-manager.io created
customresourcedefinition.apiextensions.k8s.io/certificates.cert-manager.io created
customresourcedefinition.apiextensions.k8s.io/clusterissuers.cert-manager.io created
customresourcedefinition.apiextensions.k8s.io/issuers.cert-manager.io created
serviceaccount/cert-manager-cainjector created
serviceaccount/cert-manager created
serviceaccount/cert-manager-webhook created
clusterrole.rbac.authorization.k8s.io/cert-manager-cainjector created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-issuers created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-clusterissuers created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-certificates created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-orders created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-challenges created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-ingress-shim created
clusterrole.rbac.authorization.k8s.io/cert-manager-cluster-view created
clusterrole.rbac.authorization.k8s.io/cert-manager-view created
clusterrole.rbac.authorization.k8s.io/cert-manager-edit created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-approve:cert-manager-io created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-certificatesigningrequests created
clusterrole.rbac.authorization.k8s.io/cert-manager-webhook:subjectaccessreviews created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-cainjector created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-issuers created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-clusterissuers created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-certificates created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-orders created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-challenges created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-ingress-shim created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-approve:cert-manager-io created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-certificatesigningrequests created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-webhook:subjectaccessreviews created
role.rbac.authorization.k8s.io/cert-manager-cainjector:leaderelection created
role.rbac.authorization.k8s.io/cert-manager:leaderelection created
role.rbac.authorization.k8s.io/cert-manager-webhook:dynamic-serving created
rolebinding.rbac.authorization.k8s.io/cert-manager-cainjector:leaderelection created
rolebinding.rbac.authorization.k8s.io/cert-manager:leaderelection created
rolebinding.rbac.authorization.k8s.io/cert-manager-webhook:dynamic-serving created
service/cert-manager-cainjector created
service/cert-manager created
service/cert-manager-webhook created
deployment.apps/cert-manager-cainjector created
deployment.apps/cert-manager created
deployment.apps/cert-manager-webhook created
mutatingwebhookconfiguration.admissionregistration.k8s.io/cert-manager-webhook created
validatingwebhookconfiguration.admissionregistration.k8s.io/cert-manager-webhook created
deployment.apps/cert-manager condition met
deployment.apps/cert-manager-cainjector condition met
deployment.apps/cert-manager-webhook condition met
validatingwebhookconfiguration.admissionregistration.k8s.io/cert-manager-webhook condition met
```
{{< /expand >}}

## Step 3: Grant RBAC to the operator

Paste the RBAC command from the Bindplane UI. It creates a ClusterRole and ClusterRoleBinding named `opentelemetry-operator-rbac-creator` for the operator's service account. This one has no secrets in it, so here it is in full:

```shell
kubectl apply -f - <<'BINDPLANE_EOF'
# Grants the upstream OpenTelemetry Operator permission to create the
# per-collector ClusterRole/ClusterRoleBinding that cluster receivers
# (k8s_events, k8sobjects, kubeletstats, k8s_cluster, ...) require.
#
# At startup the operator runs a SubjectAccessReview to decide whether it can
# manage cluster-scoped RBAC, and caches the answer. Without this grant in place
# first, it silently skips RBAC creation and collector pods fail their cluster
# API calls with 403 until the operator is restarted — so this is applied ahead
# of the upstream operator release manifest.
#
# The subject is the controller-manager ServiceAccount that release creates.
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: opentelemetry-operator-rbac-creator
rules:
  - apiGroups: ["rbac.authorization.k8s.io"]
    resources: ["clusterroles", "clusterrolebindings", "roles", "rolebindings"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  # bind/escalate are required so the operator can create (Cluster)RoleBindings
  # that reference the rules it generates.
  - apiGroups: ["rbac.authorization.k8s.io"]
    resources: ["clusterroles", "roles"]
    verbs: ["bind", "escalate"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: opentelemetry-operator-rbac-creator
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: opentelemetry-operator-rbac-creator
subjects:
  - kind: ServiceAccount
    name: opentelemetry-operator-controller-manager
    namespace: opentelemetry-operator-system
BINDPLANE_EOF
```

```shell
clusterrole.rbac.authorization.k8s.io/opentelemetry-operator-rbac-creator created
clusterrolebinding.rbac.authorization.k8s.io/opentelemetry-operator-rbac-creator created
```

Notice that the ServiceAccount it binds to doesn't exist yet. That's expected: the operator creates it in the next step.

{{< notice info >}}
Run this **before** installing the operator. Otherwise, collectors that read the Kubernetes API get `403` errors until the operator restarts.
{{< /notice >}}

## Step 4: Install the OpenTelemetry Operator

```shell
kubectl apply -f https://github.com/open-telemetry/opentelemetry-operator/releases/download/v0.164.0/opentelemetry-operator.yaml &&
  echo "Waiting for the operator to start (up to 5 minutes)..." &&
  kubectl wait --for=condition=Available deployment/opentelemetry-operator-controller-manager -n opentelemetry-operator-system --timeout=300s &&
  echo "Waiting for the operator webhook's CA to be issued..." &&
  kubectl wait --for=jsonpath='{.webhooks[0].clientConfig.caBundle}' validatingwebhookconfiguration/opentelemetry-operator-validating-webhook-configuration --timeout=300s
```

{{< notice info >}}
The operator version in the UI changes as Bindplane updates it. This post was written with **v0.164.0**. Use whatever version your install instructions show.
{{< /notice >}}

The operator uses cert-manager straight away: notice the `Certificate` and `Issuer` it creates for its own webhook.

{{< expand "OpenTelemetry Operator install output" >}}
```shell
namespace/opentelemetry-operator-system created
customresourcedefinition.apiextensions.k8s.io/instrumentations.opentelemetry.io created
customresourcedefinition.apiextensions.k8s.io/opampbridges.opentelemetry.io created
customresourcedefinition.apiextensions.k8s.io/opentelemetrycollectors.opentelemetry.io created
customresourcedefinition.apiextensions.k8s.io/targetallocators.opentelemetry.io created
serviceaccount/opentelemetry-operator-controller-manager created
role.rbac.authorization.k8s.io/opentelemetry-operator-leader-election-role created
clusterrole.rbac.authorization.k8s.io/opentelemetry-operator-manager-role created
clusterrole.rbac.authorization.k8s.io/opentelemetry-operator-metrics-reader created
clusterrole.rbac.authorization.k8s.io/opentelemetry-operator-proxy-role created
rolebinding.rbac.authorization.k8s.io/opentelemetry-operator-leader-election-rolebinding created
clusterrolebinding.rbac.authorization.k8s.io/opentelemetry-operator-manager-rolebinding created
clusterrolebinding.rbac.authorization.k8s.io/opentelemetry-operator-proxy-rolebinding created
service/opentelemetry-operator-controller-manager-metrics-service created
service/opentelemetry-operator-webhook-service created
deployment.apps/opentelemetry-operator-controller-manager created
certificate.cert-manager.io/opentelemetry-operator-serving-cert created
issuer.cert-manager.io/opentelemetry-operator-selfsigned-issuer created
mutatingwebhookconfiguration.admissionregistration.k8s.io/opentelemetry-operator-mutating-webhook-configuration created
validatingwebhookconfiguration.admissionregistration.k8s.io/opentelemetry-operator-validating-webhook-configuration created
Waiting for the operator to start (up to 5 minutes)...
deployment.apps/opentelemetry-operator-controller-manager condition met
Waiting for the operator webhook's CA to be issued...
validatingwebhookconfiguration.admissionregistration.k8s.io/opentelemetry-operator-validating-webhook-configuration condition met
```
{{< /expand >}}

The operator installs four CRDs: `OpenTelemetryCollector`, `OpAMPBridge`, `Instrumentation` and `TargetAllocator`. Bindplane uses the first two.

## Step 5: Install the OpAMP Bridge

Paste the bridge command from the Bindplane UI. It's a `kubectl apply -f - <<'BINDPLANE_EOF' ... BINDPLANE_EOF` heredoc like the RBAC step, but it's long and contains your secret key, so it isn't reproduced here. It creates:

* the `bindplane` namespace
* the `otel-bridge` service account and the `otel-bridge-bindplane` ClusterRole/ClusterRoleBinding, which let the bridge manage `OpenTelemetryCollector` resources
* the `bindplane-collector-permissions-bindplane` ClusterRole/ClusterRoleBinding, the union of the cluster read permissions the collectors will need
* the `bindplane-secrets` Secret
* the `OpAMPBridge` resource, which the operator turns into the bridge Deployment

Cluster-scoped objects have the namespace in their names (`-bindplane`), so a second Bindplane cluster in another namespace can be installed beside this one.

```shell
namespace/bindplane created
serviceaccount/otel-bridge created
clusterrole.rbac.authorization.k8s.io/otel-bridge-bindplane created
clusterrolebinding.rbac.authorization.k8s.io/otel-bridge-bindplane created
clusterrole.rbac.authorization.k8s.io/bindplane-collector-permissions-bindplane created
clusterrolebinding.rbac.authorization.k8s.io/bindplane-collector-permissions-bindplane created
secret/bindplane-secrets created
opampbridge.opentelemetry.io/amrith-home-k8s-in-raspberrypi-5 created
```

## Step 6: Verify the connection

```shell
kubectl get pods -n bindplane
kubectl get pods -n opentelemetry-operator-system
kubectl get pods -n cert-manager
```

```shell
NAME                                                             READY   STATUS    RESTARTS   AGE
amrith-home-k8s-in-raspberrypi-5-opamp-bridge-844f4fcddb-fqf72   1/1     Running   0          56s

NAME                                                        READY   STATUS    RESTARTS   AGE
opentelemetry-operator-controller-manager-f6cb855b6-9bxs7   1/1     Running   0          2m4s

NAME                                       READY   STATUS    RESTARTS   AGE
cert-manager-677ff4974c-xdg56              1/1     Running   0          6m36s
cert-manager-cainjector-596f694bff-kt822   1/1     Running   0          6m36s
cert-manager-webhook-587c4d4dc6-88m9x      1/1     Running   0          6m36s
```

That's five pods in total: three for cert-manager, one for the operator and one for the bridge. The bridge pod is named after the `OpAMPBridge` resource (`amrith-home-k8s-in-raspberrypi-5-opamp-bridge-<hash>`). There are no collectors yet, because we haven't defined any workloads. In Bindplane, the cluster's **Details** card changes to **Connected** and shows the bridge pod name and version.

The cluster's **Details** card shows **Connected**, the bridge pod, the `bindplane` namespace and the operator version (`v0.164.0`). You can see it on the left of the screenshot in Step 7a.

Notice the two names. The **Name** is the display name you typed (`Amrith-Home-k8s-in-RaspberryPi-5`). The **Resource Name** is the lowercase version (`amrith-home-k8s-in-raspberrypi-5`), and that's the one used for Kubernetes objects and Bindplane configuration names.

From here on, everything is done in the Bindplane UI. The bridge applies your changes to the cluster.

## Step 7: Add the collector workloads

Bindplane offers three workload types:

| Workload type | Kubernetes kind | Use it for |
|---|---|---|
| **Kubernetes Gateway** | StatefulSet or Deployment | Receiving OTLP from apps and other collectors |
| **Kubernetes Node** | DaemonSet (one pod per node) | Container logs, kubelet metrics |
| **Kubernetes Cluster** | Deployment (one pod) | Kubernetes events, cluster-level metrics |

Each workload gets its own Bindplane configuration, named `<cluster>-<workload>-config`.

### 7a. Gateway (sized for a Pi)

By default, a gateway **autoscales from 2 to 10 replicas**. That's sensible for a production cluster, but far too much for one Pi with 8 GB of RAM.

1. On the cluster page, under **Collector Workloads**, click **Add Collector Workload** and pick **Kubernetes Gateway**.
2. **Workload Name:** `Gateway`. Bindplane shows that it **will be created as "gateway"**.
3. **Workload Mode:** `Deployment`. We don't need stable pod identities, and this **can't be changed after the workload is created**.
4. Click **Confirm**.

{{< img src="/images/bindplane-k8s/add-gateway-workload.png" title="Add Collector Workload" caption="The connected cluster (left) and the Add Collector Workload dialog with a Kubernetes Gateway in Deployment mode (right)" alt="Bindplane Add Collector Workload dialog" >}}

The create dialog only asks for a name and a mode. The sizing is set **after** the workload is created. Click **Gateway** in the **Collector Workloads** list to open **Edit Collector Workload**:

{{< img src="/images/bindplane-k8s/edit-gateway-workload.png" title="Edit Collector Workload" caption="Gateway workload: its configuration, collector image and autoscaling pinned to a single replica" alt="Bindplane Edit Collector Workload drawer" >}}

The drawer shows:

* **Configuration:** `amrith-home-k8s-in-raspberrypi-5-gateway-config`. Bindplane created this configuration for the workload, and it's where we'll add the Dynatrace destination in Step 8.
* **Image:** `ghcr.io/dynatrace/dynatrace-bindplane-otel-collector:1.6.3`. My Bindplane organisation uses Dynatrace's build of the Bindplane collector. Yours may show a different image, depending on your Bindplane edition.
* **Autoscaling:** on by default, with a minimum and maximum replica count and target CPU and memory utilisation (60% each).
* **Advanced:** the Workload Mode and Namespace, both read-only now, plus the **Additional Spec**.

5. Leave **Autoscaling** ticked, and set **Minimum Replicas** to `1` and **Maximum Replicas** to `2`. The gateway normally runs one pod. If it gets busy (60% CPU or memory), the autoscaler can add a second, but never more. The autoscaler uses metrics-server, which we installed earlier.
6. Further down in **Advanced** is the **Additional Spec** field: *"Additional OpenTelemetryCollector CRD spec fields as YAML, deep-merged into the generated CRD spec."* Bindplane pre-fills it with sensible defaults:

{{< img src="/images/bindplane-k8s/edit-gateway-additional-spec.png" title="Additional Spec" caption="The read-only Workload Mode and Namespace, and Bindplane's default Additional Spec" alt="Bindplane Edit Collector Workload Advanced section with Additional Spec" >}}

The **Namespace** is read-only too. As the hint explains, changing it would make the operator delete and recreate the collector, which changes its Service hostname and every destination that points at it.

```yaml
resources:
  requests:
    memory: 500Mi
    cpu: 250m
  limits:
    memory: 500Mi
# Let the persistent-queue exporters drain before shutdown; the default 30s
# drops in-flight batches on scale-down or rolling update.
terminationGracePeriodSeconds: 500
```

The 500 Mi memory **limit** is fine on a Pi. The **requests** are worth lowering, though. Kubernetes schedules pods by what they *request*, not by what they actually use. On a single 8 GB node, every reserved megabyte is one the OpenTelemetry Demo can't be scheduled into later. A gateway on a home lab uses far less than 500 Mi, so reserve less and keep the same ceiling:

```yaml
resources:
  requests:
    memory: 256Mi
    cpu: 100m
  limits:
    memory: 500Mi
# Let the persistent-queue exporters drain before shutdown; the default 30s
# drops in-flight batches on scale-down or rolling update.
terminationGracePeriodSeconds: 500
```

I kept `terminationGracePeriodSeconds: 500`. It gives the gateway up to about 8 minutes to send what's still queued before it shuts down, so no telemetry is lost during a rollout. The cost is that a rollout can take a while to finish.

7. Click **Save**.

{{< img src="/images/bindplane-k8s/edit-gateway-final.png" title="Gateway sized for a Pi" caption="Final gateway settings: 1 to 2 replicas and lower memory and CPU requests" alt="Bindplane gateway workload with autoscaling 1 to 2 and tuned Additional Spec" >}}

Two things fit together here. Lowering each pod's request to 256 Mi means that, even when the gateway scales to two pods, it reserves about the same memory (512 Mi) as a single pod with Bindplane's defaults.

The operator creates a Service named `<workload>-collector`, so the gateway is reachable in-cluster at:

```text
gateway-collector.bindplane.svc.cluster.local:4317   # OTLP gRPC
gateway-collector.bindplane.svc.cluster.local:4318   # OTLP HTTP
```

**This is the endpoint the OpenTelemetry Demo will send to in the next post.**

### 7b. Node collector

1. **Add Collector Workload > Kubernetes Node**
2. **Workload Name:** `Node`. Its mode is fixed: a **DaemonSet**, so one collector pod runs on every node.
3. In its configuration, add two sources:
   * **Kubernetes Container:** container logs for every pod, read from `/var/log/pods`, with namespace, pod and container names attached. Exclude the `otel-demo` namespace. The demo services already send their logs over OTLP (see the next post), so reading their log files as well would send every demo log line to Dynatrace twice.
   * **Kubelet:** node, pod and container CPU, memory, filesystem and network metrics.

{{< notice warning >}}
**Gotcha: point the Kubelet source at the node IP, not the hostname.** By default, the kubelet receiver connects to the kubelet on port 10250 using the node's **hostname** (`rp5-debian-k8s`). A pod can't resolve that name. Cluster DNS (CoreDNS) only knows Services and Pods, not the hostnames of the machines. The logs arrived fine, but there were no node metrics until I changed the Kubelet source's endpoint from the hostname to the **node IP**.
{{< /notice >}}

Logs and kubelet stats live on each node, which is why they're collected by the DaemonSet. On a single Pi that's one pod, but the same configuration covers every node you add later.

### 7c. Cluster collector

1. **Add Collector Workload > Kubernetes Cluster**
2. **Workload Name:** `Cluster`. It runs as a single-pod **Deployment**. Cluster-wide data such as events must only be collected once, no matter how many nodes there are.
3. In its configuration, add two sources:
   * **Kubernetes Cluster:** cluster state, such as pod phases, container restarts, Deployment and DaemonSet replica counts, and node conditions.
   * **Kubernetes Events:** scheduling decisions, OOM kills, image pulls and failed probes, sent as logs.

The cluster now has three workloads, each with its own configuration, all running collector `v1.6.3`:

{{< img src="/images/bindplane-k8s/collector-workloads.png" title="Collector Workloads" caption="Gateway (Deployment), Node (DaemonSet) and Cluster (Deployment), each 1/1 ready" alt="Bindplane Collector Workloads list with Gateway, Node and Cluster" >}}

Only the Gateway shows a **Fleet / Gateway**. Bindplane registers it as a gateway that other collectors can send to.

## Step 8: Send to Dynatrace

Bindplane's recommended pattern is that **only the gateway holds backend credentials**. The node and cluster collectors send to the gateway, and the gateway sends to Dynatrace.

### 8a. Create a Dynatrace access token

In Dynatrace, open **Access Tokens > Generate new token** and give it these scopes:

* `openTelemetryTrace.ingest`
* `metrics.ingest`
* `logs.ingest`

Your OTLP endpoint is `https://<your-environment-id>.live.dynatrace.com/api/v2/otlp`.

### 8b. Add the destination to the gateway configuration

1. Open **Configurations** > `amrith-home-k8s-in-raspberrypi-5-gateway-config`. Its **Platform** is **Kubernetes Gateway**, its **Collector Role** is **Gateway**, and it already has a **Bindplane Gateway** source.
2. Click **Destination > Dynatrace (OTLP).** Enter your environment URL and the token.

{{< img src="/images/bindplane-k8s/gateway-config-dynatrace.png" title="Gateway configuration" caption="The gateway configuration in Draft: the Bindplane Gateway source on the left and the Dynatrace (OTLP) destination on the right" alt="Bindplane gateway configuration pipeline with Dynatrace OTLP destination" >}}

The boxes between the source and the destination are processor slots. Each shows its throughput (`0 B/m` until data flows).

3. In the **Metrics** pipeline, click the processor slot before the destination and add a **Cumulative to Delta** processor. The Logs and Traces pipelines don't need it.

{{< notice warning >}}
Dynatrace only accepts OTLP metrics with **delta** temporality. The kubelet receiver, the cluster receiver, the OpenTelemetry Demo and span metrics all produce **cumulative** counters. Without this processor, gauges such as memory usage arrive, but counters such as CPU time and network bytes are rejected. Doing the conversion once at the gateway covers every collector and app that sends to it.
{{< /notice >}}

4. Click **Start Rollout**.

The same source and destination appear in all three pipelines (**Logs**, **Metrics** and **Traces**). The screenshot below was taken on the first rollout, before the Cumulative to Delta processor was added to the Metrics pipeline:

{{< img src="/images/bindplane-k8s/gateway-config-rolled-out.png" title="Gateway configuration rolled out" caption="Logs, Metrics and Traces pipelines through the gateway, and the collectors that have run this configuration" alt="Bindplane gateway configuration after rollout with three pipelines and the collectors list" >}}

Don't worry about the **Disconnected** collectors at the bottom. Each time the gateway's settings change, the operator replaces its pod, and every pod registers in Bindplane as a new collector labelled `ephemeral: true`. Only the newest pod (`gateway-collector-699c58f596-hkn98`, on configuration version 3) is **Connected**. The older ones are pods that no longer exist.

### 8c. Point the node and cluster collectors at the gateway

Bindplane creates a **Bindplane Gateway** destination named `amrith-home-k8s-in-raspberrypi-5 / gateway`, which points at the gateway Service.

1. Open `amrith-home-k8s-in-raspberrypi-5-node-config`, add the `amrith-home-k8s-in-raspberrypi-5 / gateway` destination, and click **Start Rollout**.
2. Do the same for `amrith-home-k8s-in-raspberrypi-5-cluster-config`.

The gateway config itself has no sources besides **Bindplane Gateway**. That source is an OTLP receiver on 4317/4318 and accepts logs, metrics and traces from any sender, whether that's the Node and Cluster collectors here or the OpenTelemetry Demo in the next post.

{{< notice info >}}
**Why are the Traces pipelines empty?** None of these sources produce traces. Container logs, kubelet stats, cluster state and events are all logs or metrics. Traces come from **applications**, so the gateway's Traces pipeline stays at `0 B/m` until the OpenTelemetry Demo is running.
{{< /notice >}}

## Step 9: Verify

On the cluster:

```shell
kubectl get opentelemetrycollectors -n bindplane
kubectl get pods,svc -n bindplane
kubectl top pods -n bindplane
kubectl top pods -n opentelemetry-operator-system
kubectl top pods -n cert-manager
```

```shell
NAME                                              MODE         VERSION   READY   AGE   IMAGE                                                        MANAGEMENT
opentelemetrycollector.opentelemetry.io/cluster   deployment   0.164.0   1/1     71m   ghcr.io/dynatrace/dynatrace-bindplane-otel-collector:1.6.3   managed
opentelemetrycollector.opentelemetry.io/gateway   deployment   0.164.0   1/1     16h   ghcr.io/dynatrace/dynatrace-bindplane-otel-collector:1.6.3   managed
opentelemetrycollector.opentelemetry.io/node      daemonset    0.164.0   1/1     73m   ghcr.io/dynatrace/dynatrace-bindplane-otel-collector:1.6.3   managed
```

Each Bindplane workload is an `OpenTelemetryCollector` resource. The bridge created them, and the operator manages them (`MANAGEMENT: managed`).

{{< notice info >}}
**Where's the pipeline?** If you look at one of these resources (`kubectl get opentelemetrycollector node -n bindplane -o yaml`), its config contains only `nop` receivers and exporters, plus an `opamp` extension pointing at `wss://app.bindplane.com/v1/opamp`. That's a **startup config**. When the collector starts, it connects to Bindplane over OpAMP and receives the real pipeline (your sources, processors and destinations) from there. That's why a rollout in the UI doesn't need any `kubectl`, and why the Kubernetes resource never shows your actual sources.
{{< /notice >}}

{{< expand "Pods and Services" >}}
```shell
NAME                                                                 READY   STATUS    RESTARTS   AGE
pod/amrith-home-k8s-in-raspberrypi-5-opamp-bridge-844f4fcddb-fqf72   1/1     Running   0          18h
pod/cluster-collector-88957974c-qckm9                                1/1     Running   0          71m
pod/gateway-collector-699c58f596-hkn98                               1/1     Running   0          2m6s
pod/node-collector-nfmbs                                             1/1     Running   0          73m

NAME                                                    TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)                      AGE
service/amrith-home-k8s-in-raspberrypi-5-opamp-bridge   ClusterIP   10.110.237.10    <none>        80/TCP                       18h
service/cluster-collector                               ClusterIP   10.106.62.243    <none>        8888/TCP                     71m
service/cluster-collector-extension                     ClusterIP   10.99.189.131    <none>        13133/TCP                    71m
service/cluster-collector-headless                      ClusterIP   None             <none>        8888/TCP                     71m
service/cluster-collector-monitoring                    ClusterIP   10.104.184.215   <none>        8888/TCP                     71m
service/gateway-collector                               ClusterIP   10.110.148.32    <none>        8888/TCP,4317/TCP,4318/TCP   16h
service/gateway-collector-extension                     ClusterIP   10.108.246.122   <none>        13133/TCP                    16h
service/gateway-collector-headless                      ClusterIP   None             <none>        8888/TCP,4317/TCP,4318/TCP   16h
service/gateway-collector-monitoring                    ClusterIP   10.98.165.63     <none>        8888/TCP                     16h
service/node-collector                                  ClusterIP   10.111.250.107   <none>        8888/TCP                     73m
service/node-collector-extension                        ClusterIP   10.103.120.73    <none>        13133/TCP                    73m
service/node-collector-headless                         ClusterIP   None             <none>        8888/TCP                     73m
service/node-collector-monitoring                       ClusterIP   10.98.67.107     <none>        8888/TCP                     73m
```
{{< /expand >}}

The operator creates four Services per collector:

* `<name>-collector` is the main Service. Only the gateway's exposes the OTLP ports **4317** and **4318**, alongside **8888** (the collector's own metrics).
* `<name>-collector-headless` is the same, but without a cluster IP.
* `<name>-collector-monitoring` exposes the collector's own metrics on 8888.
* `<name>-collector-extension` is the health check on 13133.

The gateway's autoscaler:

```shell
NAME                                                    REFERENCE                        TARGETS                        MINPODS   MAXPODS   REPLICAS   AGE
horizontalpodautoscaler.autoscaling/gateway-collector   OpenTelemetryCollector/gateway   memory: 23%/60%, cpu: 1%/60%   1         2         1          16h
```

{{< notice info >}}
The HPA's percentages are relative to the pod's **request**, not its limit. The gateway uses 60 Mi of its 256 Mi request, so it shows `23%`. A second pod starts once usage stays above 60% of the request, about 154 Mi. Lowering the request makes the gateway scale out earlier.
{{< /notice >}}

The collectors themselves are tiny:

```shell
NAME                                                             CPU(cores)   MEMORY(bytes)
amrith-home-k8s-in-raspberrypi-5-opamp-bridge-844f4fcddb-fqf72   1m           19Mi
cluster-collector-88957974c-qckm9                                2m           42Mi
gateway-collector-699c58f596-hkn98                               1m           60Mi
node-collector-nfmbs                                             1m           42Mi
```

### Troubleshooting: follow the data

If something doesn't show up, every collector reports what it received and sent on port 8888. This loop prints those counters for all three collectors:

```shell
for c in node cluster gateway; do
  echo "=== $c ==="
  kubectl run -n bindplane curl-$c --rm -i --quiet --image=curlimages/curl --restart=Never -- \
    curl -s http://$c-collector-monitoring.bindplane:8888/metrics \
    | grep -E "^otelcol_(receiver_accepted|receiver_refused|exporter_sent|exporter_send_failed)"
done
```

* **`receiver_accepted` is 0 on the Node or Cluster collector:** a source isn't collecting. Check that collector's logs, for example `kubectl logs -n bindplane daemonset/node-collector --since=30m`.
* **`exporter_sent` is 0, or `exporter_send_failed` is above 0, on the Node or Cluster collector:** it can't reach the gateway, or the gateway destination isn't attached.
* **`exporter_send_failed` is above 0 on the gateway:** Dynatrace is rejecting the data. The gateway's log shows why, for example a `401`/`403` for a bad token or a missing scope.

In Dynatrace:

* **Logs:** filter on `k8s.namespace.name = kube-system` to see the control-plane pod logs from the node collector.
* **Metrics:** search for `k8s.node.` and `container.` metrics.

To see everything in one place, I built a dashboard on top of this data:

{{< img src="/images/bindplane-k8s/dt-dashboard.png" title="Dynatrace dashboard" caption="Node, workloads, Bindplane collectors, logs and Kubernetes events from the Pi" alt="Dynatrace dashboard showing node CPU, memory and disk, workloads by namespace, Bindplane collector usage, container logs and Kubernetes events" >}}

From top to bottom, it shows:

* **Node:** CPU, memory and disk use, whether the node is ready, pods by phase, and network traffic across all pods.
* **Workloads:** CPU and memory by namespace, container memory against its limit, restarts, and deployments and DaemonSets with their desired replica counts.
* **Bindplane collectors:** the collectors' own CPU and memory, the gateway's autoscaler replicas, and any warnings or errors they log. The bridge and the three collectors together use well under 0.02 cores.
* **Logs and Kubernetes events:** log volume by namespace, logs by level, recent errors, and events such as the operator reconciling the collectors.

{{< notice info >}}
Calico writes its `[INFO]` lines to stderr, and they arrive in Dynatrace marked as errors. The dashboard works out each log's level from the message text instead, so these don't inflate the error counts.
{{< /notice >}}

The only real errors on my dashboard come from the OpAMP Bridge, once an hour:

```shell
Unexpected error while receiving: websocket: close 1006 (abnormal closure): unexpected EOF
```

This is harmless. The connection between the bridge and Bindplane Cloud is closed from the far end, and the bridge reconnects straight away. Nothing in the cluster changes, and the collectors keep sending data the whole time.

You can [download the dashboard JSON](/files/dynatrace/rpi5-k8s-bindplane-otel-dashboard.json) and import it from **Dashboards → Upload**. It has a **Cluster** and a **Namespace** filter at the top. Its last section, for the OpenTelemetry Demo, stays empty until the next post.

### How much did this cost the Pi?

```shell
kubectl top node
```

| | Memory used |
|---|---|
| Before Bindplane | 1775 Mi (22%) |
| After Bindplane (cert-manager, operator, bridge, 3 collectors) | 2401 Mi (30%) |

```shell
NAME             CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)
rp5-debian-k8s   190m         4%       2401Mi          30%
```

The whole Bindplane stack costs about **630 Mi** of RAM and almost no CPU. The bridge and the three collectors account for only about 160 Mi of that. The rest is cert-manager, the OpenTelemetry Operator, and the node's own overhead for the extra pods. That leaves about 5.5 GB for the OpenTelemetry Demo.

## Uninstalling

Remove things in this order, so the operator can clean up the collectors it created:

1. In Bindplane, **remove each workload** (gateway, node, cluster).
2. Follow Bindplane's [uninstall guide](https://docs.bindplane.com/deployment/kubernetes/collector/kubernetes-clusters/uninstall) to remove the bridge, operator and cert-manager.
3. Delete the cluster in Bindplane.

{{< notice info >}}
Deleting the cluster in the Bindplane UI does **not** remove anything from Kubernetes.
{{< /notice >}}

## Conclusion

Bindplane's **Topology** view shows the result in one picture:

{{< img src="/images/bindplane-k8s/topology-logs-24h.png" title="Topology" caption="Logs over 24 hours: the Node and Cluster configurations (left) send to the gateway (middle), which sends to Dynatrace (right)" alt="Bindplane topology view showing node and cluster configurations flowing through the gateway to Dynatrace" >}}

The two configurations on the left are the Node and Cluster collectors, sending about 6 MB and 5 MB of logs a day. Both go to the gateway in the middle (about 11 MB a day in total), which sends them to the Dynatrace destination on the right. The **Other** boxes are unrelated collectors in the same Bindplane organisation that happen to use the same Dynatrace destination. They aren't part of this cluster. Bindplane still shows them, grouped as **Other Configurations**, even when the view is filtered, which is also why the destination's total is much larger than the 11 MB coming from the Pi.

To recap, with a handful of `kubectl` commands and the rest done in the Bindplane UI, the Pi now has:

* the **Bindplane Kubernetes operator** (cert-manager, the OpenTelemetry Operator and the OpAMP Bridge), connected to Bindplane Cloud with outbound connections only
* a **gateway** collector, sized for a Pi (1 to 2 replicas, 256 Mi requests), holding the only copy of the Dynatrace credentials
* a **node** collector shipping container logs and kubelet metrics, and a **cluster** collector shipping cluster state and Kubernetes events
* all of that for about **630 Mi of RAM** and almost no CPU

From now on, pipeline changes happen in the Bindplane UI: add a processor, change a destination, then **Start Rollout**. The OpAMP Bridge and the collectors handle the rest.

## Next: Install the OpenTelemetry Demo

We now have a gateway at `gateway-collector.bindplane.svc.cluster.local:4317`, waiting for data. In the [next post](/posts/tech/k8s/install-otel-demo-app-k8s/), we install the OpenTelemetry Demo on the same Pi without exhausting its 8 GB, point its collector at the gateway, and replace its always-on load generator with a short burst every 5 minutes.
