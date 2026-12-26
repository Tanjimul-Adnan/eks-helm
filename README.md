# retail-shop-helm

GitOps source of truth. Apply `bootstrap/root-application.yaml` after Argo CD is installed. Argo CD watches this repository and deploys the retail shop Helm chart and the monitoring stack.

CI updates `apps/retail-shop/values-dev.yaml` by opening a PR. Merge the PR to deploy. Configure private repository credentials through a secure bootstrap/secret-management process.

## Prometheus and Grafana

The root Argo CD application discovers both application manifests in `bootstrap/`.
The `monitoring` application installs the pinned `kube-prometheus-stack` chart
in the `monitoring` namespace. Prometheus retains 24 hours of metrics, Grafana
uses ephemeral storage, and Alertmanager is disabled. Prometheus and Grafana
services are internal to the cluster.

Prometheus also discovers annotated pods in the `retail-shop` namespace. The
application charts already expose their metrics endpoints (`/metrics` or
`/actuator/prometheus`), so this scrape job works unchanged on EKS and Minikube.
Check app targets with `up{job="retail-store-pods"}` in Prometheus.

The stack was verified on a clean Minikube profile with 2 CPUs and 8 GiB. The
existing `minikube-8gb` profile also has 2 CPUs, and its retail-store workloads
already reserve most of that capacity; provide additional CPU headroom before
running both workloads together.

For end-to-end application metrics on either EKS or Minikube, push these
manifests and let Argo CD sync the `monitoring` application. The standalone Helm
command below is only a stack smoke test and does not apply the GitOps scrape
job for retail-store pods.

To test the stack directly on Minikube before the Git changes are available to
Argo CD:

```powershell
minikube -p minikube-8gb start --driver=docker
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update prometheus-community
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack `
  --namespace monitoring --create-namespace --version 96.9.4 `
  --set alertmanager.enabled=false `
  --set grafana.persistence.enabled=false `
  --set grafana.service.type=ClusterIP `
  --set prometheus.prometheusSpec.retention=24h `
  --set prometheus.prometheusSpec.resources.requests.cpu=50m `
  --set prometheus.prometheusSpec.resources.requests.memory=512Mi `
  --set prometheus.prometheusSpec.resources.limits.memory=1Gi `
  --set prometheus.service.type=ClusterIP
kubectl rollout status deployment/monitoring-grafana -n monitoring --timeout=20m
kubectl rollout status deployment/monitoring-kube-prometheus-operator -n monitoring --timeout=20m
kubectl rollout status deployment/monitoring-kube-state-metrics -n monitoring --timeout=20m
kubectl rollout status daemonset/monitoring-prometheus-node-exporter -n monitoring --timeout=20m
kubectl rollout status statefulset/prometheus-monitoring-kube-prometheus-prometheus -n monitoring --timeout=20m
kubectl get pods,services -n monitoring
```

In separate terminals, forward the services and open Grafana at
`http://localhost:3000` and Prometheus at `http://localhost:9090`:

```powershell
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
```

Retrieve the Grafana admin password from the generated Secret without storing
it in this repository:

```powershell
$encoded = kubectl get secret monitoring-grafana -n monitoring -o jsonpath='{.data.admin-password}'
if ($LASTEXITCODE -ne 0 -or -not $encoded) { throw "Grafana admin password Secret is unavailable." }
[System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($encoded))
```

Check Prometheus targets at `http://localhost:9090/targets`; Kubernetes
components should report `UP`. Argo CD manages the same release after the
bootstrap change is pushed and the root application syncs.
