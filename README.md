# ♠️ Blackjack GitOps Repo

GitOps repository for the Blackjack project: the Helm chart and the Argo CD applications.

> 📖 **This is one of three repositories.** For the architecture and full deployment guide, start at **[blackjack-infra](https://github.com/srueda99/blackjack-infra)**.

## Layout

| Path                | Content                                                                                 |
| ------------------- | --------------------------------------------------------------------------------------- |
| `blackjack/`        | Helm chart. `values.yaml` is for local clusters, `values-eks.yaml` overrides it for AWS |
| `argocd/root.yaml`  | App-of-apps: the only manifest applied by hand                                          |
| `argocd/app/`       | One Argo CD application per component                                                   |
| `argocd/manifests/` | Plain manifests: secret store, storage class, Grafana secret                            |

## Sync order

| Wave | Component                                               |
| ---- | ------------------------------------------------------- |
| 0    | metrics-server                                          |
| 1    | External Secrets Operator, AWS Load Balancer Controller |
| 2    | ClusterSecretStore and `gp3` StorageClass               |
| 3    | Grafana credentials                                     |
| 4    | Prometheus and Grafana                                  |
| 5    | Blackjack                                               |

Values such as the database endpoint, VPC ID and image tag are updated by pull requests from the other two repositories.

## Local install

```bash
helm upgrade --install blackjack ./blackjack -n blackjack --create-namespace --set secret.DB_PASSWORD=change-me
```
