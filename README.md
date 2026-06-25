# Kubernetes Monitoring Dashboard

A basic but realistic monitoring setup for a Kubernetes workload: a Java
(Spring Boot) service instrumented with Micrometer, scraped by Prometheus,
visualized in Grafana, with alerting rules for pod/cluster health.

## Architecture

```
                 ┌─────────────────────────┐
                 │   k8s-monitor-app pod    │  x3 replicas
                 │  (Spring Boot + Actuator)│
                 │  /actuator/prometheus    │
                 └────────────┬─────────────┘
                              │ scraped every 15s
                              ▼
   kube-state-metrics ──▶ ┌──────────────┐ ◀── node-exporter
   (pod/deployment/node      │  Prometheus  │     (node CPU/mem)
    object state)            └──────┬───────┘
                                     │ evaluates alert rules
                                     ▼
                              ┌──────────────┐
                              │ Alertmanager │ ──▶ Slack/email (you configure)
                              └──────────────┘
                                     │
                                     ▼
                              ┌──────────────┐
                              │   Grafana    │ ──▶ Cluster Health dashboard
                              │              │ ──▶ Pod Monitoring dashboard
                              └──────────────┘
```

- **kube-state-metrics** and **node-exporter** (installed as part of the
  `kube-prometheus-stack` Helm chart) provide the *infrastructure* metrics:
  pod status, restarts, node CPU/memory, deployment replica counts.
- The **Java app** provides *application* metrics: request rate, error
  rate, order-processing latency (p50/p95/p99) — the kind of thing you'd
  actually care about for a real service, not just "is the pod up."
- **Grafana** ties both together into two dashboards.
- **Prometheus alerting rules** fire on crash-looping pods, not-ready pods,
  not-ready nodes, high CPU/memory, and high application error rate.

## Tech stack

- Java 17, Spring Boot 3.3, Micrometer + `micrometer-registry-prometheus`
- Prometheus, Alertmanager (via `kube-prometheus-stack` Helm chart)
- Grafana (2 dashboards, JSON-defined)
- Kubernetes (Deployment, Service, ServiceMonitor, PrometheusRule)
- Docker (multi-stage build)

## Project layout

```
app/                    Spring Boot service — the thing being monitored
k8s/                     Deployment, Service, ServiceMonitor manifests
monitoring/              Helm values for kube-prometheus-stack + alert rules
grafana-dashboards/      Cluster Health & Pod Monitoring dashboard JSON
local-dev/               docker-compose quickstart (no cluster needed)
docs/                    Demo script + interview prep notes
```

## Option A — Local quickstart (no Kubernetes cluster needed)

Good for verifying the metrics pipeline end-to-end and recording a demo.

```bash
cd local-dev
docker compose up --build

# generate some sample traffic so the dashboards have data
curl -X POST http://localhost:8080/api/load/100

# Grafana: http://localhost:3000  (admin / admin)
# Prometheus: http://localhost:9090
```

The **Pod Monitoring** dashboard's application panels (request rate, p95
latency, orders created/failed) will populate immediately. The
**Cluster Health** dashboard will be mostly empty here — there's no real
cluster, so there's no kube-state-metrics/node-exporter data. That's
expected; it's what Option B is for.

## Option B — Full Kubernetes deployment

Requires a cluster (kind, minikube, or a real one) and Helm.

```bash
# 1. Create a local cluster if you don't have one
kind create cluster --name k8s-monitor

# 2. Build & push the app image (replace with your registry)
docker build -t <YOUR_DOCKERHUB_USERNAME>/k8s-monitor-app:latest ./app
docker push <YOUR_DOCKERHUB_USERNAME>/k8s-monitor-app:latest
# If using kind, you can instead load it directly without pushing:
# kind load docker-image <YOUR_DOCKERHUB_USERNAME>/k8s-monitor-app:latest --name k8s-monitor

# 3. Update the image reference in k8s/deployment.yaml to match what you built

# 4. Install kube-prometheus-stack (Prometheus + Grafana + Alertmanager +
#    kube-state-metrics + node-exporter)
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace \
  -f monitoring/helm-values-kube-prometheus-stack.yaml

# 5. Deploy the app + scrape config + alert rules
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/servicemonitor.yaml
kubectl apply -f monitoring/alert-rules.yaml

# 6. Generate some traffic
kubectl -n k8s-monitor port-forward svc/k8s-monitor-app 8080:8080 &
curl -X POST http://localhost:8080/api/load/100

# 7. Open Grafana
kubectl -n monitoring port-forward svc/kube-prometheus-stack-grafana 3000:80
# http://localhost:3000  (admin / changeme, or whatever you set in helm values)
# Dashboards aren't auto-imported here — import the two JSON files from
# grafana-dashboards/ manually via Grafana's "Import dashboard" screen,
# or add a ConfigMap-based dashboard sidecar if you want it automated.
```

## Testing the alerting

The easiest way to see an alert actually fire:

```bash
# Force restarts to trigger PodCrashLooping
kubectl -n k8s-monitor delete pod -l app=k8s-monitor-app --grace-period=0 --force

# Or scale to 0 to trigger PodNotReady / DeploymentReplicasMismatch
kubectl -n k8s-monitor scale deployment k8s-monitor-app --replicas=0
```

Check firing alerts in Prometheus's Alerts tab (port-forward `9090`) or in
Alertmanager (port-forward the `kube-prometheus-stack-alertmanager` service).

## What's verified vs. what you should verify yourself

I wrote and reviewed all of this carefully, but I don't have a live
Kubernetes cluster, Prometheus, or Grafana instance to actually run it
against in this environment — and Maven Central isn't reachable from my
sandbox, so I couldn't run `mvn package` either. Before you put this on
your resume, actually run it (Option A first, it's the fastest sanity
check) and fix anything that doesn't match your environment — chart
version numbers, image names, and exact Grafana panel rendering are the
most likely things to need a small tweak.

## Resume bullet ideas (only use what you've actually verified)

- Built a Java/Spring Boot microservice instrumented with Micrometer,
  exposing custom business metrics (request latency percentiles, error
  rate) alongside JVM metrics via the Prometheus exposition format.
- Deployed to Kubernetes with Prometheus Operator (ServiceMonitor,
  PrometheusRule CRDs) for automatic service discovery and alerting.
- Designed two Grafana dashboards (cluster-level via kube-state-metrics/
  node-exporter, and application-level via custom app metrics) and
  alerting rules for pod crash-looping, node health, and resource
  saturation.

See `docs/interview-prep.md` for likely interview questions on this
project and how to answer them honestly.
