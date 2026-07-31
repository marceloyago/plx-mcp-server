# C4 Container Diagram

> Nível 2 — containers (processos deployáveis) dentro do PLX MCP Server.

## Diagrama

```
┌─────────────────────────────────────────────────────────┐
│                    PLX MCP Server                        │
│                                                          │
│  ┌────────────┐   ┌────────────┐   ┌────────────┐       │
│  │  Transport  │──►│   Core     │──►│  PLX API   │       │
│  │  Layer      │   │  (Registry)│   │  Client    │       │
│  │ (stdio/HTTP)│   │            │   │            │       │
│  └────────────┘   └─────┬──────┘   └─────┬──────┘       │
│                         │                │               │
│                   ┌─────▼──────┐   ┌─────▼──────┐       │
│                   │   Auth     │   │  Audit     │       │
│                   │ Middleware │   │  Logger    │       │
│                   └────────────┘   └────────────┘       │
│                                                          │
│  ┌────────────┐   ┌────────────┐                        │
│  │  Resource  │   │  Prompt    │                        │
│  │  Provider  │   │  Library   │                        │
│  └────────────┘   └────────────┘                        │
│                                                          │
└─────────────────────────────────────────────────────────┘
         │                              │
         ▼                              ▼
   [Cliente MCP]                  [PLX API]
```

## Containers

| Container | Tecnologia | Responsabilidade |
|-----------|-----------|-----------------|
| Transport Layer | Node.js | Receber JSON-RPC via stdio/SSE/HTTP |
| Core (Registry) | Node.js | Carregar manifest, despachar tools |
| PLX API Client | Node.js (fetch) | HTTP client para PLX API |
| Auth Middleware | Node.js | Validar API key / OAuth |
| Audit Logger | Node.js (pino) | Log estruturado de tool calls |
| Resource Provider | Node.js | Servir URIs plx:// |
| Prompt Library | Node.js | Templates de prompt |

## Comunicação

- Todos os containers são **in-process** (mesmo processo Node.js)
- Comunicação via chamadas de função, não rede
- Estado compartilhado em memória (stateless entre requests)
