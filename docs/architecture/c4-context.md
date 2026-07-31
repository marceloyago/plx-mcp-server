# C4 Context Diagram

> Nível 1 do modelo C4 — visão de alto nível do sistema no mundo.

## Diagrama

```
                              ┌──────────────┐
                              │   Usuário    │
                              │ (Marketeiro) │
                              └──────┬───────┘
                                     │ usa
                                     ▼
┌──────────────┐    MCP     ┌──────────────┐    HTTPS    ┌──────────────┐
│              │◄──────────►│  PLX MCP     │◄──────────► │   PLX API    │
│  MCP Client  │            │  Server      │             │  (Spy, etc)  │
│ (Claude etc) │            │              │             │              │
└──────────────┘            └──────────────┘             └──────────────┘
                                     │
                                     │ logs
                                     ▼
                              ┌──────────────┐
                              │  Observability│
                              │ (Loki/Grafana)│
                              └──────────────┘
```

## Atores

| Ator | Descrição |
|------|-----------|
| **Usuário** | Marketeiro/empreendedor que usa o ecossistema PLX |
| **MCP Client** | Claude Desktop, Claude Code, Cursor, PLX Agent |
| **PLX API** | Backend do ecossistema PLX (Spy, Genius, Type, etc) |
| **Observability** | Stack de monitoramento (logs, métricas, traces) |

## Sistemas Externos

| Sistema | Interação |
|---------|-----------|
| PLX API | Síncrono, HTTPS, auth via API key |
| OAuth Provider | PLX Identity (se OAuth2 habilitado) |
| Telemetria | Assíncrono, opt-in |
