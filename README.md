[![Header](https://capsule-render.vercel.app/api?type=waving&color=0:2496ED,100:326CE5&height=230&section=header&text=K8s%20Monitoring%20Dashboard&fontSize=38&fontColor=ffffff&animation=fadeIn&textAlignY=33&desc=Java%20%C2%B7%20Prometheus%20%C2%B7%20Grafana%20%C2%B7%20Kubernetes&descAlignY=63&descSize=16)](#)


<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&pause=1000&color=36BCF7&center=true&vCenter=true&width=600&lines=Cluster+Health+Monitoring;Pod-Level+Observability;Prometheus+Alerting+Rules;Built+with+Java+%2B+Spring+Boot)](https://git.io/typing-svg)

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

A basic but realistic monitoring setup for a Kubernetes workload: a Java (Spring Boot) service instrumented with Micrometer, scraped by Prometheus, visualized in Grafana, with alerting rules for pod and cluster health.

---

## 📑 Table of Contents

- [✨ Features](#-features)
- [🏗️ Architecture](#️-architecture)
- [🛠️ Tech Stack](#️-tech-stack)
- [📸 Screenshots](#-screenshots)
- [🚀 Quick Start](#-quick-start)
- [📁 Project Structure](#-project-structure)
- [🔔 Alerting Rules](#-alerting-rules)
- [🧪 Testing the Alerts](#-testing-the-alerts)
- [🗺️ Roadmap](#️-roadmap)
- [👤 Author](#-author)

---

## ✨ Features

- 📊 **Cluster Health** — node count/status, pod phase breakdown, cluster-wide CPU & memory, fed by `kube-state-metrics` and `node-exporter`
- 🩺 **Pod Monitoring** — per-pod CPU, memory, restarts, and status, plus real application metrics (request rate, p95 latency, error rate)
- 🚨 **Alerting** — Prometheus rules for crash-looping pods, not-ready pods/nodes, replica mismatches, resource saturation, and high app error rate
- 🐳 **Two ways to run it** — a one-command local demo (`docker compose`) with no cluster needed, or a full Kubernetes deployment with the Prometheus Operator

## 🏗️ Architecture

```mermaid
flowchart LR
    subgraph Cluster["Kubernetes Cluster"]
        A["Java App Pods (x3)<br/>Spring Boot + Micrometer"] -->|"/actuator/prometheus"| P[Prometheus]
        KSM[kube-state-metrics] --> P
        NE[node-exporter] --> P
    end
    P -->|evaluates rules| AM[Alertmanager]
    AM -->|notifies| Notify[Slack / Email]
    P --> G[Grafana]
    G --> D1[Cluster Health Dashboard]
    G --> D2[Pod Monitoring Dashboard]
```

- **kube-state-metrics** + **node-exporter** provide infrastructure metrics: pod status, restarts, node CPU/memory, deployment replica counts.
- The **Java app** provides application metrics: request rate, error rate, order-processing latency (p50/p95/p99).
- **Grafana** ties both together into two dashboards.
- **Prometheus alerting rules** fire on crash-looping pods, not-ready pods/nodes, high resource usage, and high application error rate.

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Application | Java 17, Spring Boot 3.3, Micrometer |
| Metrics | Prometheus exposition format via `micrometer-registry-prometheus` |
| Monitoring | Prometheus, Alertmanager (via `kube-prometheus-stack` Helm chart) |
| Visualization | Grafana (2 JSON-defined dashboards) |
| Orchestration | Kubernetes — Deployment, Service, ServiceMonitor, PrometheusRule |
| Containerization | Docker (multi-stage build) |

## 📸 Screenshots

<!-- Replace these with your own screenshots from docs/screenshots/ -->

## 📸 Screenshots

<table>
<tr>
<td width="50%">
<h4 align="center">🔐 Login Page</h4>
<img src="./img/Screenshot%20(545).png"/>
</td>
<td width="50%">
<h4 align="center">📊 Dashboard</h4>
<img src="./img/Screenshot%20(546).png"/>
</td>
</tr>

<tr>
<td>
<h4 align="center">🔥 Prometheus Metrics</h4>
<img src="./img/Screenshot%20(548).png"/>
</td>
<td>
<h4 align="center">🎯 Prometheus Targets</h4>
<img src="./img/Screenshot%20(549).png"/>
</td>
</tr>

<tr>
<td>
<h4 align="center">☸️ Kubernetes Monitoring</h4>
<img src="./img/Screenshot%20(550).png"/>
</td>
<td>
<h4 align="center">📈 Metrics Visualization</h4>
<img src="./img/Screenshot%20(551).png"/>
</td>
</tr>

<tr>
<td>
<h4 align="center">🚀 Performance Dashboard</h4>
<img src="./img/Screenshot%20(552).png"/>
</td>
<td>
<h4 align="center">📉 Resource Health Monitoring</h4>
<img src="./img/Screenshot%20(553).png"/>
</td>
</tr>
</table>


## 🚀 Quick Start

### Option A — Local demo (no cluster needed)

```bash
cd local-dev
docker compose up --build
```

Generate some traffic so the dashboards have data:

```bash
curl -X POST http://localhost:8080/api/load/100
```

| Service | URL | Login |
|---|---|---|
| Grafana | http://localhost:3000 | `admin` / `admin` |
| Prometheus | http://localhost:9090 | — |
| App metrics | http://localhost:8080/actuator/prometheus | — |

> Cluster-level panels will show "No data" here — there's no real cluster in this mode. See Option B for the full picture.

### Option B — Full Kubernetes deployment

```bash
# 1. Build & push the image
docker build -t <your-dockerhub-username>/k8s-monitor-app:latest ./app
docker push <your-dockerhub-username>/k8s-monitor-app:latest

# 2. Install kube-prometheus-stack
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace \
  -f monitoring/helm-values-kube-prometheus-stack.yaml

# 3. Deploy the app + monitoring config
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/servicemonitor.yaml
kubectl apply -f monitoring/alert-rules.yaml
```

## 📁 Project Structure

```
app/                    Spring Boot service — the thing being monitored
k8s/                     Deployment, Service, ServiceMonitor manifests
monitoring/              Helm values for kube-prometheus-stack + alert rules
grafana-dashboards/      Cluster Health & Pod Monitoring dashboard JSON
local-dev/               docker-compose quickstart (no cluster needed)
docs/                    Demo script + screenshots
```

## 🔔 Alerting Rules

| Alert | Trigger | Severity |
|---|---|---|
| `PodCrashLooping` | >3 restarts in 15m | 🔴 Critical |
| `PodNotReady` | Pod not ready for 5m | 🟡 Warning |
| `DeploymentReplicasMismatch` | Desired ≠ available replicas for 10m | 🟡 Warning |
| `HighPodMemoryUsage` | >85% of memory limit for 10m | 🟡 Warning |
| `HighPodCPUUsage` | >85% of CPU limit for 10m | 🟡 Warning |
| `NodeNotReady` | Node NotReady for 5m | 🔴 Critical |
| `HighOrderFailureRate` | >20% app error rate for 5m | 🟡 Warning |

## 🧪 Testing the Alerts

```bash
# Force restarts → triggers PodCrashLooping
kubectl -n k8s-monitor delete pod -l app=k8s-monitor-app --grace-period=0 --force

# Scale to zero → triggers PodNotReady / DeploymentReplicasMismatch
kubectl -n k8s-monitor scale deployment k8s-monitor-app --replicas=0
```

Watch alerts move from inactive → pending → firing in the Prometheus **Alerts** tab.

## 🗺️ Roadmap

- [ ] Automate Grafana dashboard provisioning on the full K8s deployment (ConfigMap sidecar)
- [ ] Wire Alertmanager to a real Slack/email receiver
- [ ] Add a GitHub Actions CI workflow to build & test the Java app on push

## 👤 Author

**Om Anand Dubey**


---

[![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:326CE5,100:2496ED&height=120&section=footer)](#)
