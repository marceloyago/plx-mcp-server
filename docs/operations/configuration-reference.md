# Configuration Reference

> Referência completa de todas as variáveis de configuração.

## Environment Variables (.env)

### Server

| Variável | Default | Descrição |
|----------|---------|-----------|
| `MCP_SERVER_NAME` | `plx-mcp-server` | Nome reportado no handshake |
| `MCP_SERVER_VERSION` | `0.1.0` | Versão reportada |
| `MCP_TRANSPORT` | `stdio` | Transporte: `stdio`, `sse`, `http` |
| `MCP_PORT` | `3000` | Porta para SSE/HTTP |

### Auth

| Variável | Default | Descrição |
|----------|---------|-----------|
| `MCP_AUTH_MODE` | `none` | `none`, `api-key`, `oauth2` |
| `MCP_API_KEY` | — | API key (modo `api-key`) |
| `MCP_OAUTH_CLIENT_ID` | — | OAuth client ID (modo `oauth2`) |
| `MCP_OAUTH_CLIENT_SECRET` | — | OAuth client secret |

### PLX API

| Variável | Default | Descrição |
|----------|---------|-----------|
| `PLX_API_BASE_URL` | — | URL base da API PLX |
| `PLX_API_KEY` | — | API key da PLX |
| `PLX_SPY_API_KEY` | — | API key do Spy |
| `PLX_GENIUS_API_KEY` | — | API key do Genius |

### Logging

| Variável | Default | Descrição |
|----------|---------|-----------|
| `LOG_LEVEL` | `info` | `trace`, `debug`, `info`, `warn`, `error` |
| `LOG_FORMAT` | `json` | `json` ou `text` |

### Rate Limiting

| Variável | Default | Descrição |
|----------|---------|-----------|
| `RATE_LIMIT_RPM` | `60` | Requests por minuto |
| `RATE_LIMIT_BURST` | `10` | Burst permitido |

### Telemetry (opt-in)

| Variável | Default | Descrição |
|----------|---------|-----------|
| `TELEMETRY_ENABLED` | `false` | Liga/desliga telemetria |
| `TELEMETRY_ENDPOINT` | — | Endpoint de destino |

## Precedência

1. Environment variables (runtime)
2. `.env` file
3. `mcp.json` (manifest)
4. Defaults hardcoded

## Configuração por Ambiente

| Ambiente | Auth | Transport | Log Level |
|----------|------|-----------|-----------|
| Dev (local) | `none` | stdio | debug |
| Staging | `api-key` | http | info |
| Produção | `oauth2` | http | warn |
