# Observability

> Logs, métricas e traces — os três pilares da observabilidade em produção.

## 1. Logs

### Formato

Logs estruturados JSON. Cada linha é um evento:

```json
{
  "timestamp": "2026-07-24T12:00:00.000Z",
  "level": "info",
  "event": "tool_call",
  "tool": "search_products",
  "client_id": "claude-desktop",
  "duration_ms": 340,
  "success": true
}
```

### Níveis

| Nível | Uso |
|-------|-----|
| `error` | Falha que afeta usuário (tool crashou, API fora) |
| `warn` | Degradação (latência alta, rate limit perto) |
| `info` | Eventos normais (tool call, auth, startup) |
| `debug` | Detalhe interno (schema validation, routing) |
| `trace` | Tudo (só dev) |

### O que é Logado

- Toda chamada de tool: name, client, duration, success/error
- Auth events: login, failure, token refresh
- Server lifecycle: start, shutdown, crash
- Rate limit hits

### O que NUNCA é Logado

- PLX API keys (mesmo parciais)
- Outputs de tools (podem conter PII)
- Tokens OAuth

## 2. Métricas

Exportadas via OpenTelemetry (Prometheus-compatible):

| Métrica | Tipo | Descrição |
|---------|------|-----------|
| `plx_tool_calls_total` | counter | Total de calls por tool |
| `plx_tool_duration_seconds` | histogram | Latência por tool |
| `plx_tool_errors_total` | counter | Erros por tool e error code |
| `plx_active_connections` | gauge | Conexões ativas |
| `plx_auth_failures_total` | counter | Falhas de auth |

## 3. Traces

Distributed tracing via OpenTelemetry. Cada tool call gera um span:

```
TRACE: tools/call search_products
├── auth.verify      [  2ms]
├── rate_limit.check [  1ms]
├── schema.validate  [  5ms]
├── plx_api.search   [320ms]
├── output.sanitize  [  3ms]
└── audit.log        [  1ms]
                    total: 332ms
```

## Stack Recomendada

| Componente | Ferramenta |
|------------|-----------|
| Logs | Loki / Elasticsearch |
| Métricas | Prometheus + Grafana |
| Traces | Tempo / Jaeger |
| Alertas | Alertmanager → Slack/Telegram |
