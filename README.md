# infra-k8s

Terraform do **GKE Autopilot** e da borda HTTPS do FIAP X ([`fiap-x-vcosta`](https://github.com/fiap-x-vcosta)).

Canon de produto: [`docs`](https://github.com/fiap-x-vcosta/docs). Rede, zona DNS e SAs de runtime: [`infra-bootstrap`](https://github.com/fiap-x-vcosta/infra-bootstrap).

## Escopo

- Cluster GKE Autopilot `fiap-x-gke` em `us-central1` (ciclo de demo)
- Cloud NAT na subnet do bootstrap
- Namespace Kubernetes `fiap-x`
- Workload Identity (KSA → GSA de runtime) enquanto o cluster existir
- Gateway do GKE em `api.vcosta-fiap.online` + IP/cert managed
- Rotas públicas: **somente** `/bff` → `bff-service` (`bff`) e `/bff-admin` → `bff-admin-service` (`bff-admin`); demais serviços só internos
- Operador **KEDA** (Helm `kedacore/keda` **2.21.2**, namespace `keda`) instalado no `tf-apply` e removido no `tf-destroy` — fora do state Terraform
- **Sem** GCP API Gateway; **sem** records `www`/apex/`admin` neste repo
- State remoto GCS (`fiap-x-vcosta-tfstate` / `infra-k8s`)

Root module: [`terraform/`](terraform/). Pin Terraform: **1.16.1** (alinhado a [`actions`](https://github.com/fiap-x-vcosta/actions)).

O manifesto do Gateway é [`terraform/gke-gateway.yaml.tpl`](terraform/gke-gateway.yaml.tpl) (aplicado pelo workflow; fora do state). `HTTPRoute`, Deployment e `ScaledObject` de cada serviço ficam no repositório do serviço ([ADR 007](https://github.com/fiap-x-vcosta/docs/blob/main/adrs/007-keda-processamento-worker.md)).

## Componentes

```mermaid
flowchart TB
  client["Cliente / web"]
  admin["Administrador / web-admin"]
  apiDns["api.vcosta-fiap.online"]
  gkeGw["Gateway GKE public"]
  bffRoute["HTTPRoute /bff"]
  bffAdminRoute["HTTPRoute /bff-admin"]
  bffPod["bff-service"]
  bffAdminPod["bff-admin-service"]
  internal["Services internos ClusterIP"]

  client -->|"HTTPS /bff"| apiDns
  admin -->|"HTTPS /bff-admin"| apiDns
  apiDns --> gkeGw
  gkeGw --> bffRoute --> bffPod
  gkeGw --> bffAdminRoute --> bffAdminPod
  bffPod -->|"rede do cluster"| internal
  bffAdminPod -->|"rede do cluster"| internal
```

## Entrada pública

| Item | Valor |
|------|--------|
| Host | `api.vcosta-fiap.online` |
| Gateway | `public` (`gke-l7-global-external-managed`) |
| Namespace | `fiap-x` |
| Paths públicos | `/bff` → `bff-service`; `/bff-admin` → `bff-admin-service` |
| Demais serviços | Internos (sem `HTTPRoute` público) |
| Front `www` / apex | Repo `web` (outro stack) |
| Front `admin` | Repo `web-admin` (outro stack) |

### Contrato `HTTPRoute` (repos `bff-service` e `bff-admin-service`)

O `HTTPRoute` do `bff-admin` segue o mesmo contrato, com `name: bff-admin`, `value: /bff-admin` e backend `bff-admin`. O `PathPrefix` casa por segmento: `/bff` não captura `/bff-admin`.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: bff
  namespace: fiap-x
spec:
  parentRefs:
    - name: public
      sectionName: https
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /bff
      backendRefs:
        - name: bff
          port: 80
```

Sem `HTTPRoute` de serviço, o prefixo público responde 404 no Gateway. `/system` não atravessa a borda pública.

## State (GCS)

| Item | Valor |
|------|--------|
| Bucket | `fiap-x-vcosta-tfstate` |
| Prefix deste repo | `infra-k8s` |

## CI vs CD

| Tipo | Quando | Automático? |
|------|--------|-------------|
| **CI** `fmt` + `validate` (+ `plan` em PR) | PR / push | Sim ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) |
| **`tf-apply`** | Janela da demo | Manual — apply + Gateway + Helm KEDA ([`tf-apply.yml`](.github/workflows/tf-apply.yml)) |
| **`tf-destroy`** | Fim da janela | Manual — limpa Gateway/`HTTPRoute`/LBs, uninstall KEDA, depois destroy ([`tf-destroy.yml`](.github/workflows/tf-destroy.yml)) |

Merge em `main` **nunca** liga o cluster. Callers usam [`actions`](https://github.com/fiap-x-vcosta/actions) (`require_k8s_vars: true`).

Org vars obrigatórias: `GCP_PROJECT_ID`, `GCP_REGION`, `GCP_WORKLOAD_IDENTITY_PROVIDER`, `GCP_SERVICE_ACCOUNT_EMAIL`, `GCP_GKE_CLUSTER_NAME` (`fiap-x-gke`).

## Comandos locais

```bash
cd terraform
terraform fmt -check
terraform init -backend=false
terraform validate
```

Plan/apply reais: ADC ou workflow manual; backend GCS.

## Custo na janela

Autopilot + **um** LB global (Gateway do GKE) + Cloud NAT + IP/cert. Sem segundo LB de API Gateway. Sempre `tf-destroy` / `demo-down` ao fim da janela.

## Ordem na demo

1. `infra-bootstrap` já aplicado (zona DNS + NS no registrador)
2. Este repo → **tf-apply** (cluster + `api.` + cert + Gateway), em paralelo com [`infra-events`](https://github.com/fiap-x-vcosta/infra-events)
3. Esperar certificado de `api.` **Active**
4. `tf-apply` / deploy dos serviços (`HTTPRoute` `/bff` no `bff-service` e `/bff-admin` no `bff-admin-service`)
5. Destroy inverso: serviços → este repo → `infra-events`

## Decisões (ADRs)

Ver [`docs/README.md`](docs/README.md).

## Agentes

Ver [AGENTS.md](AGENTS.md).
