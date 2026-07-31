# Performance Benchmarks

> Medimos o que importa: latência percebida pelo agente, não só throughput de servidor.

## Métricas-Chave

| Métrica | Target (p95) | Hard Limit |
|---------|-------------|------------|
| **Tool call latency** (p50) | < 500ms | 2s |
| **Tool call latency** (p95) | < 2s | 5s |
| **Tool call latency** (p99) | < 5s | 10s |
| **tools/list response** | < 50ms | 200ms |
| **Server cold start** | < 1s | 3s |
| **Memory per connection** | < 100MB | 250MB |

## Fatores que Impactam Latência

1. **PLX API response time** — latência externa, não controlável
2. **Output size** — outputs > 10KB são truncados/sanitizados
3. **Schema validation** — JSON Schema compile em startup (cacheado)
4. **Auth overhead** — OAuth verification < 20ms (cacheado)

## Benchmark Suite

```bash
# Rodar benchmarks
bun bench

# Output exemplo:
# search_products (p50):  340ms  [PASS]
# search_products (p95):  890ms  [PASS]
# get_checkout (p50):     520ms  [PASS]
# analyze_spy (p50):     1200ms  [WARN - p95 approaching limit]
```

## Monitoramento Contínuo

Em produção, latência é exportada via OpenTelemetry. Veja [docs/operations/observability.md](../operations/observability.md).

Alertas disparam quando:
- p95 > 3s por 5 min consecutivos
- Error rate > 5% em 5 min
- Cold start > 2s
