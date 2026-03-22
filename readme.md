# DevSecOps Observability Lab

## Architecture

```
Git repo (Jenkinsfile)
       │
       ▼
Jenkins pipeline ──────► kubectl apply demo-app ──► demo-app pod (nginx)
       │                                                    │
       │                                             logs & metrics
       ▼                                                    │
 [ci pod]                                                   ▼
 python-ci:lab                          ┌───────────────────────────┐
 - kubectl                              │  Grafana Alloy (DaemonSet) │
 - terraform                            │  collects pod logs         │
 - bandit / checkov                     └──────────┬────────────────┘
                                                   │
                             ┌─────────────────────┴──────────────┐
                             ▼                                     ▼
                        Loki :3100                      Prometheus :9090
                        (log storage)                  (metrics storage)
                             │                                     │
                             └──────────────┬─────────────────────┘
                                            ▼
                                    Grafana :3000
                                    (dashboards)
                                            │
                                    Alertmanager :9093
                                    (alert routing)
```

## Stack

| Component        | Image                            | Purpose                        |
|-----------------|----------------------------------|-------------------------------|
| Jenkins          | `localhost:32000/jenkins-secops:lab` | CI/CD pipeline             |
| Demo App         | `localhost:32000/nginx:stable`   | Monitored application          |
| Prometheus       | `localhost:32000/prometheus:lab` | Metrics scraping & alerting    |
| Grafana          | `localhost:32000/grafana:lab`    | Dashboards & visualisation     |
| Loki             | `localhost:32000/loki:lab`       | Log aggregation                |
| Grafana Alloy    | `localhost:32000/alloy:lab`      | Log/metric collection agent    |
| Alertmanager     | `prom/alertmanager:latest`       | Alert routing & grouping       |

> **Note:** Fluentd + OpenSearch replaced by **Loki + Alloy** to match the images
> already pre-pulled in `setup-lab-vm.sh`. Alloy is Grafana's modern replacement
> for Fluentd and ships logs directly to Loki with zero extra config.

---

## Directory Structure

```
observability-lab/
├── setup-lab-vm.sh                  # Run once to prep the VM
├── Jenkinsfile                      # CI/CD pipeline
├── 00-namespace.yaml
├── 05-demo-app.yaml
├── jenkins/
│   ├── rbac/
│   │   ├── 01-jenkins-sa.yaml
│   │   └── 02-jenkins-rbac.yaml
│   ├── 03-jenkins-pvc.yaml
│   ├── 04-jenkins-deployment.yaml
│   └── pod-templates/
│       ├── deploy.yaml
│       ├── python.yaml
│       └── devops.yaml
├── prometheus/
│   ├── 06-prometheus-config.yaml    # scrape configs
│   ├── 07-prometheus-alert-rules.yaml
│   └── 08-prometheus-deployment.yaml
├── alertmanager/
│   └── 09-alertmanager.yaml
├── grafana/
│   ├── 10-grafana-deployment.yaml   # includes datasource provisioning
│   └── 11-grafana-dashboards.yaml   # auto-provisioned dashboard
├── logging/
│   ├── 12-loki.yaml
│   └── 13-alloy-daemonset.yaml
└── chaos/
    └── 14-chaos-pods.yaml
```

---

## Quick Start

### Step 1 — Prepare the VM (once only)

```bash
chmod +x setup-lab-vm.sh
sudo ./setup-lab-vm.sh
```

If it fails due to disk space:
```bash
sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
sudo resize2fs /dev/ubuntu-vg/ubuntu-lv
# then re-run setup-lab-vm.sh
```

### Step 2 — Deploy Jenkins and RBAC

```bash
kubectl apply -f 00-namespace.yaml
kubectl apply -f jenkins/rbac/
kubectl apply -f jenkins/03-jenkins-pvc.yaml
kubectl apply -f jenkins/04-jenkins-deployment.yaml
```

Wait for Jenkins:
```bash
kubectl rollout status deployment/jenkins -n observability --timeout=120s
```

### Step 3 — Run the Jenkins pipeline

1. Open Jenkins at `http://<NODE_IP>:32043`
2. Create a new **Pipeline** job
3. Point it at this repo (or paste the Jenkinsfile directly)
4. Click **Build Now**

The pipeline will deploy the full observability stack and demo-app in order.

### Step 4 — Access the UIs

| UI           | URL                         | Credentials |
|-------------|------------------------------|-------------|
| Jenkins      | `http://<NODE_IP>:32043`    | (configured on first run) |
| Prometheus   | `http://<NODE_IP>:32090`    | none |
| Alertmanager | `http://<NODE_IP>:32093`    | none |
| Grafana      | `http://<NODE_IP>:32300`    | admin / admin |

Get your node IP:
```bash
kubectl get nodes -o wide
```

---

## Chaos Scenarios

Apply these to intentionally trigger alerts and observe them in Grafana + Alertmanager:

```bash
kubectl apply -f chaos/14-chaos-pods.yaml
```

| Pod/Deployment    | What it does                        | Alert triggered              |
|------------------|--------------------------------------|------------------------------|
| `crashloop-test`  | Exits immediately, restarts forever | `PodCrashLooping` (critical) |
| `broken-deployment` | Bad image tag, pods fail to start | `DeploymentReplicasMismatch` (warning) |
| `cpu-stress`      | Spins Python CPU loop               | Visible in Grafana node graph |

Clean up chaos:
```bash
kubectl delete -f chaos/14-chaos-pods.yaml
```

---

## Key Design Decisions

**Why Loki + Alloy instead of Fluentd + OpenSearch?**
Both `grafana/loki` and `grafana/alloy` are already pre-pulled in `setup-lab-vm.sh`.
Alloy is Grafana's current-generation collector (successor to Promtail/Agent), and
Loki integrates natively with Grafana — meaning one dashboard shows both metrics and
logs with no extra datasource configuration.

**Why ClusterRole instead of Role for Jenkins?**
The pipeline deploys into the `observability` namespace but also needs to read node
and pod metadata cluster-wide for `kubernetes_sd_configs` in Prometheus. Using a
single ClusterRole avoids split permissions.

**Why numbered file prefixes (00-, 01-, ...)?**
`kubectl apply -f . --recursive` processes files alphabetically. The numeric prefixes
guarantee apply order: namespace → RBAC → storage → workloads → config → monitoring.
