# hentouane-k3s-homelab-gitops

Source of truth for what runs on the k3s homelab cluster. ArgoCD watches this repo
(app-of-apps) and renders each component's Helm chart with the values in `values/`.

| App | Chart | Namespace | Wave |
|---|---|---|---|
| `argocd` | `argo/argo-cd` (ArgoCD manages itself) | argocd | -2 |
| `traefik-crds` | `traefik/traefik-crds` | (cluster) | -1 |
| `traefik` | `traefik/traefik` | traefik | 0 |
| `monitoring` | `prometheus-community/kube-prometheus-stack` | monitoring | 0 |
| `dashboards` | kustomize `dashboards/` (this repo) | monitoring | 1 |
| `pihole` | git [helm-pihole-k3s](https://github.com/Hentouane/helm-pihole-k3s) `charts/pihole` | pihole | 1 |
| `media` | git [helm-k3s-media-server](https://github.com/Hentouane/helm-k3s-media-server) | media | 1 |

Not managed here (owned by k3s): coredns, metrics-server, local-path-provisioner,
`gateway-api-crd` HelmChart.

```
bootstrap/root-app.yaml   # applied once by hand
apps/                     # one Application per component + AppProject "homelab"
values/                   # Helm values per app ($values/values/<app>.yaml)
```

## Day-to-day
- Change something: edit `values/<app>.yaml` or bump `targetRevision` in `apps/<app>.yaml`, push to `main`.
  ArgoCD polls every ~5 min (or hit *Refresh* in the UI).
- UI: http://argocd.radi. CLI: `argocd login argocd.radi --grpc-web --plaintext --skip-test-tls`
  (without `--skip-test-tls` the CLI probes TLS, hits traefik's default cert and aborts).
- No DNS for `.radi` (e.g. pihole down)? Use the CLI's own port-forward:
  `argocd login pf --port-forward --port-forward-namespace argocd --plaintext --name argocd-pf`.
- If traefik is down: `kubectl -n argocd port-forward svc/argocd-server 8080:80`.
- Do **not** use `helm upgrade/uninstall` on these releases anymore. `helm list` won't show them.

## Manual prerequisites (secrets, never committed)
Create these before the apps that need them sync:

```bash
# media: VPN credentials for transmission-openvpn (already exists on the current cluster)
kubectl create namespace media
kubectl -n media create secret generic openvpn \
  --from-literal=username='<VPN_USERNAME>' --from-literal=password='<VPN_PASSWORD>'

# pihole: web UI / API password (referenced via values/pihole.yaml -> webPassword.existingSecret)
kubectl create namespace pihole
kubectl -n pihole create secret generic pihole-web --from-literal=password='<PASSWORD>'

# monitoring: Grafana admin login (referenced via values/monitoring.yaml -> grafana.admin.existingSecret)
kubectl create namespace monitoring
kubectl -n monitoring create secret generic grafana-admin \
  --from-literal=admin-user=admin --from-literal=admin-password='<PASSWORD>'
```

ArgoCD never creates or deletes these: they aren't rendered by any chart.

## Monitoring
- Grafana: http://grafana.radi (bundled Kubernetes/node dashboards). Prometheus UI: http://prometheus.radi.
  Both need a Pi-hole local DNS record pointing at traefik, like `argocd.radi`.
- No alerting: Alertmanager and the alert-only rule groups are disabled; recording rules stay
  because the bundled dashboards use them.
- Scrape something new: add a `ServiceMonitor`/`PodMonitor` in any namespace (no `release` label needed).
- Dashboards as code live in `dashboards/` (folder *Homelab* in Grafana):
  - `homelab-overview.json`: nodes (CPU, memory, temperature, disk, network), namespaces, pods near
    their memory limit, restarts with their reason.
  - `traefik.json`: Traefik's official Kubernetes dashboard (vendored, fed by traefik's ServiceMonitor).
  - Add one: drop the JSON in `dashboards/` and add a `configMapGenerator` entry in its `kustomization.yaml`.
    Dashboards edited in the Grafana UI can't be saved over provisioned ones: *Export -> JSON*, commit it here.
- k3s embeds controller-manager, scheduler, kube-proxy and etcd and binds them to localhost, so those
  targets are disabled.

## Bootstrap (new or rebuilt cluster)
```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm install argocd argo/argo-cd --version 10.20.0 -n argocd --create-namespace -f values/argocd.yaml
kubectl apply -f bootstrap/root-app.yaml
# the argocd Application now owns the release; drop helm's record so nobody `helm upgrade`s it:
kubectl -n argocd delete secret -l owner=helm,name=argocd
# initial admin password, then change it and delete the bootstrap secret:
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
argocd login argocd.radi --grpc-web --plaintext --skip-test-tls && argocd account update-password
kubectl -n argocd delete secret argocd-initial-admin-secret
```
Keep the `--version` here in sync with `apps/argocd.yaml`.
