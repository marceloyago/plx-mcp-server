# Telemetry & Analytics

> O que medimos, como armazenamos e quem vê.

## Princípio

Telemetria é **opt-in**. Nenhum dado é coletado sem consentimento explícito do usuário via config.

## O que é Coletado (quando opt-in)

| Evento | Dados | Retenção |
|--------|-------|----------|
| `tool_call` | tool name, latency, error code, success | 30 dias |
| `server_start` | version, transport, uptime | 30 dias |
| `auth_failure` | reason code (sem credenciais) | 7 dias |

## O que NUNCA é Coletado

- PLX API keys
- Dados de produtos/ofertas retornados pelas tools
- PII de usuários
- Conteúdo de prompts ou outputs
- IPs de clientes

## Implementação

```yaml
# .env
TELEMETRY_ENABLED=false  # default false
TELEMETRY_ENDPOINT=https://telemetry.plx.dev/v1/events
```

## Dashboards

Quando habilitado, telemetria alimenta dashboards:

- **Tool usage** — quais tools são mais chamadas
- **Error rate** — quais error codes aparecem mais
- **Latency** — p50/p95/p99 por tool
- **Adoption** — quantos clientes ativos

## Compliance

- LGPD/GDPR compliant: sem PII, sem tracking individual
- Dados agregados e anônimos
- Usuário pode desabilitar a qualquer momento
- Exportação/deleção sob requisição
