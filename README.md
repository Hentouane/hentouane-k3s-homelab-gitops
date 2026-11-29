# hentouane-k3s-homelab-gitops

Source of truth for what runs on the k3s homelab cluster. ArgoCD watches this repo
(app-of-apps) and renders each component's Helm chart with the values in `values/`.

| App | Chart | Namespace | Wave |
|---|---|---|---|
| `argocd` | `argo/argo-cd` (ArgoCD manages itself) | argocd | -2 |
| `traefik-crds` | `traefik/traefik-crds` | (cluster) | -1 |
| `traefik` | `traefik/traefik` | traefik | 0 |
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
```

ArgoCD never creates or deletes these: they aren't rendered by any chart.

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

## One-time migration from the hand-installed Helm releases (done 2026-11-29)
Kept for reference. Backups taken at the time: `~/k3s-migration-backup-2026-11-29` on the admin workstation.

0. **Backups / checks**
   - `sudo k3s etcd-snapshot save` on rpi4.
   - `helm get manifest <rel> -n <ns> > <rel>.yaml` for media, pihole, traefik.
   - Copy pihole's PVC data (`/etc/pihole`).
   - Make sure LAN clients have a fallback DNS besides pihole.
   - Check `/etc/rancher/k3s/config.yaml` on rpi4 disables the bundled traefik (`disable: [traefik]`).
1. **Merge and release the chart changes**
   - helm-pihole-k3s `feature/argocd` → `main` (chart 0.2.0, read by ArgoCD straight from git; the stale gh-pages Helm repo is no longer used).
   - helm-k3s-media-server `feature/argocd` → `main`. This changes the media chart in place (digest-pinned images, PV/PVC protected).
2. **Reinstall ArgoCD.** The old one was a raw `install.yaml` v3.3.2 with 0 Applications, so nothing is lost:
   ```bash
   kubectl delete -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.3.2/manifests/install.yaml
   kubectl delete namespace argocd   # also removes the stale initial-admin, kubeshark repo and IP cluster secrets + old ingress
   ```
   Then follow **Bootstrap** above. ArgoCD comes back without dex or notifications, with resource limits, and off rpi3.
3. **Traefik.** The CRDs are still owned by the k3s leftover release `traefik-crd` (Traefik v2.10 era):
   ```bash
   argocd app sync traefik-crds   # SSA takes over + upgrades CRDs
   kubectl -n kube-system delete secret -l owner=helm,name=traefik-crd   # drop stale Helm record, CRDs stay
   argocd app diff traefik        # expect empty (besides tracking annotations)
   argocd app sync traefik
   ```
   Then uncomment `automated` in `apps/traefik-crds.yaml` and `apps/traefik.yaml`.
4. **Pihole.** `argocd app diff pihole` should show only the PVC annotations, the pinned image
   (one pod restart). Then run `argocd app sync pihole`. Server-side apply doesn't remove fields still owned by
   helm's field manager, so the old plaintext `WEBPASSWORD` env had to be removed by hand with a
   `kubectl patch --type=json` (op `remove`).
   Next, create the `pihole-web` secret, enable it in `values/pihole.yaml`, and turn on `automated`.
5. **Media.** `argocd app diff media` should show the PV/PVC annotations and the pinned images
   (each pod restarts once). Then run `argocd app sync media` and turn on `automated`.
6. **Detach Helm.** Delete only the release records, **never** run `helm uninstall`:
   ```bash
   kubectl -n media   delete secret -l owner=helm,name=media
   kubectl -n pihole  delete secret -l owner=helm,name=pihole
   kubectl -n traefik delete secret -l owner=helm,name=traefik
   helm list -A   # only gateway-api-crd should remain
   ```
7. **Cleanup.** Delete the unused namespaces `kubeshark`, `monitoring` and `mssql` (orphan Service only).

## Verify
- `argocd app list --grpc-web`: everything `Synced` / `Healthy`.
- `curl -H 'Host: jellyfin.radi' http://192.168.1.149` (also sonarr, radarr, bazarr, jackett, transmission, flare, argocd); `dig @192.168.1.149 example.com`.
- Self-heal: `kubectl -n media scale deploy/bazarr --replicas=0` reverts within a reconcile.
- `kubectl get crd ingressroutes.traefik.io -o jsonpath='{.metadata.annotations}'` no longer references `traefik-crd`.
- `kubectl -n argocd get pods -o wide`: nothing on rpi3.
