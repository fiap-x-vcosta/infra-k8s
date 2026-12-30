# Documentação

Comece pelo [`README.md`](../README.md) na raiz.

Os ADRs da org moram no repositório [`docs`](https://github.com/fiap-x-vcosta/docs/tree/main/adrs). Os que regem este stack:

| ADR | Conteúdo |
|-----|----------|
| [ADR 007](https://github.com/fiap-x-vcosta/docs/blob/main/adrs/007-keda-processamento-worker.md) | KEDA no `processamento-worker` |
| [ADR 009](https://github.com/fiap-x-vcosta/docs/blob/main/adrs/009-backoffice-bff-dedicado.md) | Backoffice com `bff-admin` em `/bff-admin` |
| [ADR 010](https://github.com/fiap-x-vcosta/docs/blob/main/adrs/010-gke-autopilot-tf-destroy.md) | GKE Autopilot, NAT e ciclo `tf-destroy` |
| [ADR 011](https://github.com/fiap-x-vcosta/docs/blob/main/adrs/011-gke-gateway-borda-publica.md) | Gateway do GKE em `api.<domínio>`; paths públicos `/bff` e `/bff-admin` |
