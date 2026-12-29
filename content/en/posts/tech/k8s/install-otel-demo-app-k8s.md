---
title: "Kubernetes: Running the OpenTelemetry Demo on a Raspberry Pi 5 with Bindplane"
description: "Install the OpenTelemetry Demo on a single-node Raspberry Pi 5 Kubernetes cluster, slim it down to fit 8 GB of RAM, reuse its built-in collector to send logs, metrics and traces through a Bindplane gateway, and replace the aggressive load generator with a CronJob."
date: 2026-12-26T11:00:00+10:00
draft: true
image: images/otel-demo-pi-k8s.svg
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


# Running the OpenTelemetry Demo on a Raspberry Pi 5 with Bindplane

The [OpenTelemetry Demo](https://opentelemetry.io/docs/demo/) ("Astronomy Shop") is a microservices web store written in a dozen languages. Every service is instrumented with OpenTelemetry. It's the best way to get realistic traces, metrics and logs into an observability backend.

Out of the box, though, it's built for a laptop or a real cluster, not a Raspberry Pi. It ships its own Jaeger, Prometheus, Grafana and OpenSearch, plus a load generator that never stops.

This is part two of the series. In [part one](/posts/tech/k8s/install-bindplane-k8s-operator-rpi5/), we installed the Bindplane Kubernetes operator and a gateway collector in the `bindplane` namespace. In this post, we:

1. Install the demo in the `otel-demo` namespace with Helm.
2. Turn off everything we don't need, so it fits in 8 GB.
3. **Reuse the demo's built-in collector**, but point it at the Bindplane gateway.
4. Replace the always-on load generator with a **Kubernetes CronJob that runs for 60 seconds every 5 minutes**.

## Architecture

```text
 namespace: otel-demo                                   namespace: bindplane
┌─────────────────────────────────────────────┐        ┌──────────────────────┐
│ frontend, cart, checkout, payment, ...      │        │                      │
│        │ OTLP/HTTP :4318                    │        │  gateway-collector   │──▶ Dynatrace
│        ▼                                    │  OTLP  │  (Bindplane managed) │
│ otel-collector (demo's own, contrib)        │──────▶ │                      │
│  + k8s attributes, span metrics,            │ :4317  └──────────────────────┘
│    kafka / postgres metrics, redaction      │
│                                             │
│ load-generator CronJob (*/5 * * * *) ───────┼──▶ frontend-proxy
└─────────────────────────────────────────────┘
```

### Why reuse the demo's collector?

We could point every demo service straight at the Bindplane gateway. But the demo's collector already does useful, demo-specific work:

* adds Kubernetes attributes (`k8s.pod.name`, `k8s.namespace.name`, and so on) to every signal
* generates **span metrics** (request rate, errors, duration) from traces
* scrapes Kafka, PostgreSQL and Valkey
* redacts the fake credit card numbers the payment service emits

So we keep it, and only change **where it exports to**. The services keep sending to `otel-collector:4318`, so none of their settings change.

## Prerequisites

* The Raspberry Pi 5 cluster from the [setup guide](/posts/tech/k8s/install-k8s-raspberrypi/)
* The Bindplane operator and gateway from [part one](/posts/tech/k8s/install-bindplane-k8s-operator-rpi5/). Check the gateway Service exists:

```shell
kubectl get svc -n bindplane gateway-collector
```

### Install Helm

The demo is distributed as a Helm chart. Install Helm on the Pi:

```shell
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4 | bash
helm version
```

### Add the OpenTelemetry Helm repository

```shell
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm repo update
helm search repo open-telemetry/opentelemetry-demo
```

{{< expand "helm search output" >}}
```shell
TODO: paste output
```
{{< /expand >}}

This post uses chart version **0.43.1** (demo version **3.2.0**).

## Why the defaults won't fit on a Pi

These are the memory **limits** the chart sets for its heaviest parts:

| Component | Memory limit | Needed here? |
|---|---|---|
| load-generator (Locust + Chromium) | 1500 Mi | Replaced by a CronJob |
| OpenSearch | 1100 Mi | No, logs go to Dynatrace |
| Kafka | 700 Mi | Yes, used by checkout, accounting and fraud-detection |
| Jaeger | 600 Mi | No, traces go to Dynatrace |
| Prometheus | 512 Mi | No, metrics go to Dynatrace |
| Grafana | 500 Mi | No |
| chatbot | 500 Mi | No, it's a UI for the agent |
| mcp | 500 Mi | No, the agent runs with `MCP_ENABLED=False` |
| agent | 500 Mi | Kept, the load generator calls it |
| recommendation | 500 Mi | Yes |

Turning off the observability backends and the load generator saves roughly **5 GB of limits**. That's the difference between "runs fine" and "OOM-killed in a loop".

{{< notice info >}}
Why limits matter so much: the demo sets memory **limits** but no **requests**. When a container has only a limit, Kubernetes sets its request to the same value. The scheduler then reserves the full limit for every pod, even if the pod uses much less. On a single node, the total of those reservations decides whether new pods get scheduled or stay `Pending`.
{{< /notice >}}

## The values file

Create `values-rpi5.yaml`:

```yaml
# OpenTelemetry Demo, slimmed down for a Raspberry Pi 5 (8 GB)
# Telemetry goes to the Bindplane gateway in the "bindplane" namespace.

# --- Turn off the built-in observability backends ---
jaeger:
  enabled: false
prometheus:
  enabled: false
grafana:
  enabled: false
opensearch:
  enabled: false

# --- Turn off components we don't need ---
components:
  load-generator:
    enabled: false   # replaced by a CronJob, see below
  chatbot:
    enabled: false
  mcp:
    enabled: false
  telemetry-docs:
    enabled: false

# --- Reuse the demo collector, export to Bindplane ---
opentelemetry-collector:
  presets:
    # The Bindplane node/cluster collectors already collect infrastructure
    # metrics. Don't collect them twice.
    hostMetrics:
      enabled: false
    kubeletMetrics:
      enabled: false
    clusterMetrics:
      enabled: false
    # Keep this one: it adds k8s.* attributes to app telemetry.
    kubernetesAttributes:
      enabled: true

  config:
    exporters:
      # Remove exporters for the backends we disabled
      otlp_grpc/jaeger: null
      otlp_http/prometheus: null
      opensearch: null
      otlp_grpc/firepit: null
      # Send everything to the Bindplane gateway
      otlp_grpc/bindplane:
        endpoint: gateway-collector.bindplane.svc.cluster.local:4317
        tls:
          insecure: true
        sending_queue:
          batch: {}

    processors:
      resource:
        attributes:
          - key: service.instance.id
            from_attribute: k8s.pod.uid
            action: insert
          - key: k8s.cluster.name
            value: amrith-home-k8s-in-raspberrypi-5
            action: upsert

    service:
      pipelines:
        traces:
          exporters: [otlp_grpc/bindplane, span_metrics]
        metrics:
          exporters: [otlp_grpc/bindplane]
        logs:
          exporters: [otlp_grpc/bindplane]
        # No profiling backend in this setup
        profiles: null
```

A few notes on this file:

* **Lists are replaced, maps are merged.** Helm merges our values over the chart's defaults. A list, such as a pipeline's `exporters`, replaces the default list completely. That's how we remove `debug` and the Jaeger, Prometheus and OpenSearch exporters from the pipelines.
* **`null` deletes a key.** Setting an exporter to `null` removes its definition from the rendered config.
* **The demo collector speaks OpAMP too.** It reports to the demo's own `opamp-server`. That's harmless, so it's left as it is.

## Install the demo

```shell
helm install otel-demo open-telemetry/opentelemetry-demo \
  --version 0.43.1 \
  --namespace otel-demo --create-namespace \
  -f values-rpi5.yaml
```

Watch it come up:

```shell
kubectl get pods -n otel-demo -w
```

{{< notice info >}}
Be patient. The JVM services (`ad`, `fraud-detection`, `kafka`) and the first image pulls take several minutes on a Pi. A few restarts while Kafka starts are normal.
{{< /notice >}}

{{< expand "kubectl get pods -n otel-demo output" >}}
```shell
TODO: paste output
```
{{< /expand >}}

### Check the collector config

Make sure the rendered collector config only exports to Bindplane:

```shell
kubectl get configmap -n otel-demo -l app.kubernetes.io/name=opentelemetry-collector -o yaml | grep -A12 "exporters:"
```

Check the collector logs for export errors:

```shell
kubectl logs -n otel-demo daemonset/otel-collector-agent --tail=50
```

{{< expand "Collector logs" >}}
```shell
TODO: paste output
```
{{< /expand >}}

## Tame the load generator

By default, the load generator runs **Locust** with 5 users, plus a headless **Chromium** browser user, **forever**. Each user waits only 1 to 10 seconds between requests. On a Pi, that alone uses up to 1.5 GB of RAM and keeps the CPU busy all day.

Locust has no "run every N minutes" setting, but Kubernetes does: a **CronJob**. We use the same load-generator image in headless mode, with 2 users and no browser, and stop after 60 seconds. Locust exits, the pod ends, and the memory is freed until the next run.

Create `load-generator-cronjob.yaml`:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: load-generator
  namespace: otel-demo
  labels:
    app.kubernetes.io/component: load-generator
spec:
  schedule: "*/5 * * * *"          # every 5 minutes
  concurrencyPolicy: Forbid         # never overlap runs
  successfulJobsHistoryLimit: 1
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      backoffLimit: 0               # don't retry a failed run, wait for the next one
      activeDeadlineSeconds: 180    # hard stop, just in case
      ttlSecondsAfterFinished: 600
      template:
        metadata:
          labels:
            app.kubernetes.io/component: load-generator
        spec:
          restartPolicy: Never
          containers:
            - name: load-generator
              # Must match the demo version (chart appVersion)
              image: ghcr.io/open-telemetry/demo:3.2.0-load-generator
              env:
                # --- Locust: small burst, then exit ---
                - name: LOCUST_HOST
                  value: http://frontend-proxy:8080
                - name: LOCUST_HEADLESS
                  value: "true"
                - name: LOCUST_USERS
                  value: "2"
                - name: LOCUST_SPAWN_RATE
                  value: "1"
                - name: LOCUST_RUN_TIME
                  value: "60s"
                - name: LOCUST_EXIT_CODE_ON_ERROR
                  value: "0"        # failed requests are part of the demo, don't fail the Job
                - name: LOCUST_BROWSER_TRAFFIC_ENABLED
                  value: "false"    # no Chromium on the Pi
                # --- Same settings the chart gives the load generator ---
                - name: FLAGD_HOST
                  value: flagd
                - name: FLAGD_PORT
                  value: "8013"
                - name: FLAGD_OFREP_PORT
                  value: "8016"
                - name: AGENT_ENDPOINT
                  value: agent
                - name: AGENT_PORT
                  value: "8010"
                - name: IPV6_ENABLED
                  value: "false"
                - name: PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION
                  value: python
                # --- The load generator is traced too ---
                - name: OTEL_SERVICE_NAME
                  value: load-generator
                - name: OTEL_EXPORTER_OTLP_ENDPOINT
                  value: http://otel-collector:4318
                - name: OTEL_RESOURCE_ATTRIBUTES
                  value: service.namespace=opentelemetry-demo,service.version=3.2.0,service.criticality=low
              resources:
                requests:
                  cpu: 100m
                  memory: 128Mi
                limits:
                  memory: 400Mi
```

Apply it, and trigger one run right away instead of waiting up to 5 minutes:

```shell
kubectl apply -f load-generator-cronjob.yaml
kubectl create job -n otel-demo --from=cronjob/load-generator load-generator-manual
kubectl logs -n otel-demo job/load-generator-manual -f
```

{{< expand "Load generator run output" >}}
```shell
TODO: paste output
```
{{< /expand >}}

Check the schedule:

```shell
kubectl get cronjob,jobs -n otel-demo
```

{{< notice tip >}}
Want more or less traffic? Change `schedule`, `LOCUST_USERS` or `LOCUST_RUN_TIME`, then run `kubectl apply` again. To pause traffic completely: `kubectl patch cronjob load-generator -n otel-demo -p '{"spec":{"suspend":true}}'`
{{< /notice >}}

## Browse the store

Expose the frontend proxy on the Pi's LAN address:

```shell
kubectl port-forward -n otel-demo --address 0.0.0.0 svc/frontend-proxy 8080:8080
```

Then open these pages from another machine:

* Web store: `http://192.168.1.88:8080/`
* Feature flags UI: `http://192.168.1.88:8080/feature/`

TODO: screenshot of the store

{{< notice info >}}
The browser-side telemetry (`frontend-web`) is configured to send to `http://localhost:8080/otlp-http/...`. It only arrives if you port-forward **on the machine running the browser**. Server-side telemetry isn't affected.
{{< /notice >}}

## See it in Bindplane and Dynatrace

In **Bindplane**, open the `amrith-home-k8s-in-raspberrypi-5-gateway-config` configuration. The throughput on the Bindplane Gateway source should jump every 5 minutes when the CronJob runs.

TODO: Bindplane screenshot showing the 5-minute bursts

In **Dynatrace**:

* **Distributed Traces:** filter on `service.namespace = opentelemetry-demo`. Look for traces starting at `frontend-proxy` and fanning out to `checkout`, `payment`, `kafka`, and so on.
* **Logs:** filter on `k8s.namespace.name = otel-demo`.
* **Metrics:** search for `traces.span.metrics` (from the span metrics connector), `kafka.` and `postgresql.`.

TODO: Dynatrace screenshots

### Break something on purpose

The demo ships with feature flags that inject failures. Open `http://192.168.1.88:8080/feature/` and enable, for example, `paymentFailure` or `adHighCpu`. Wait for the next load-generator run, and watch the errors appear in Dynatrace.

## How much RAM is left?

```shell
kubectl top node
kubectl top pods -n otel-demo --sort-by=memory
```

{{< expand "Resource usage" >}}
```shell
TODO: paste output
```
{{< /expand >}}

| | Memory used |
|---|---|
| Kubernetes only | TODO |
| + Bindplane operator and collectors | TODO |
| + OpenTelemetry Demo (slimmed) | TODO |

If you still need more headroom, these are the next things to turn off. Each one removes a chunk of interesting telemetry:

```yaml
components:
  kafka:
    enabled: false
  accounting:
    enabled: false
  fraud-detection:
    enabled: false
```

## Uninstall

```shell
kubectl delete -f load-generator-cronjob.yaml
helm uninstall otel-demo -n otel-demo
kubectl delete namespace otel-demo
```

The Bindplane gateway keeps running and is ready for the next workload.
