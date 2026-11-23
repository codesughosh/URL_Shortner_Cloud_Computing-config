# URL Shortener — Deployment Config

This repository is the **desired state** of the `url-shortener` deployment.
It holds the Helm chart and nothing else.

Application code lives in
[codesughosh/URL_Shortner_Cloud_Computing](https://github.com/codesughosh/URL_Shortner_Cloud_Computing).

---

## How a deploy happens

```
app repo: merge to main
        │
        ▼
GitHub Actions: test → build image → push to GHCR
        │
        │  commits a new image.tag to THIS repo
        ▼
helm/url-shortener/values.yaml      ◀── ArgoCD watches this file
        │
        ▼
Kubernetes cluster reconciles to match
```

Nothing runs `kubectl` or `helm install` against the cluster. CI's final act is
a **Git commit here**. ArgoCD pulls from this repo and makes the cluster match.

### Why this is a separate repository

- CI holds no cluster credentials — there is nothing to leak
- `git log` on this repo **is** the deployment history
- A rollback is `git revert`, not a live `kubectl` session
- ArgoCD's self-heal reverts anything changed by hand in the cluster

---

## The one line that changes

`helm/url-shortener/values.yaml`:

```yaml
image:
  repository: ghcr.io/codesughosh/url_shortner_cloud_computing
  tag: "a1b2c3d"      # <-- CI rewrites this on every merge to main
```

The tag is the 7-character commit SHA from the app repo. It is never `latest`,
so every running pod traces back to exactly one commit — confirm with:

```
curl http://localhost:8080/health
```

---

## Rolling back

Find the deploy commit you want to undo, then:

```
git revert <commit-sha>
git push
```

ArgoCD picks up the change and redeploys the previous image within seconds.
No cluster access required.

---

## Enabling monitoring

Once `kube-prometheus-stack` is installed in the cluster, set:

```yaml
serviceMonitor:
  enabled: true
```

Commit and push. Prometheus begins scraping `/metrics` automatically.

---

## Verifying the chart locally

```
helm lint helm/url-shortener
helm template rel helm/url-shortener
```

---

## Layout

```
.
├── helm/url-shortener/
│   ├── Chart.yaml
│   ├── values.yaml              # the deployment's source of truth
│   └── templates/
│       ├── deployment.yaml      # rolling update, probes, security context
│       ├── service.yaml
│       ├── configmap.yaml       # app config; checksum annotation rolls pods
│       ├── hpa.yaml             # optional autoscaling
│       ├── servicemonitor.yaml  # optional Prometheus scrape config
│       └── ingress.yaml         # optional external access
└── .gitattributes
```
