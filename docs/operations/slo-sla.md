# SLO & SLA

> Service Level Objectives e Agreements.

## SLOs (Service Level Objectives)

| Métrica | SLO | Janela |
|---------|-----|--------|
| **Disponibilidade** | 99.5% | 30 dias |
| **Latência tool call (p95)** | < 2s | 24h |
| **Latência tools/list** | < 100ms | 24h |
| **Error rate** | < 1% | 24h |
| **Cold start** | < 2s | sempre |

## Error Budget

Com 99.5% de disponibilidade em 30 dias (43200 min), temos **216 min/mês** de downtime permitido.

| Consumo do Budget | Ação |
|-------------------|------|
| < 50% | Normal |
| 50-75% | Monitorar,freeze de features |
| 75-100% | Code freeze, focar em estabilidade |
| > 100% | Postmortem obrigatório, freeze total |

## SLA (Service Level Agreement)

Para clientes enterprise/PCCASK que consomem o servidor:

| Nível | Uptime | Latência p95 | Suporte |
|-------|--------|-------------|---------|
| **Standard** | 99% | 5s | Best-effort |
| **Premium** | 99.5% | 2s | 4h resposta |
| **Enterprise** | 99.9% | 1s | 1h resposta |

## Medição

SLOs são medidos pela telemetria (opt-in do servidor) e exportados para:
- Grafana dashboard: `plx-mcp-slo-overview`
- Alertmanager: alerta quando SLO em risco
