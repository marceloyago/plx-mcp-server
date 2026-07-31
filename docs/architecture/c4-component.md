# C4 Component Diagram

> Nível 3 — componentes internos do Core (Registry).

## Core Registry

```
┌─────────────────────────────────────────────┐
│                 Core (Registry)               │
│                                               │
│  ┌──────────────┐    ┌──────────────┐        │
│  │   Manifest   │    │   Tool       │        │
│  │   Loader     │───►│   Registry   │        │
│  │ (mcp.json)   │    │              │        │
│  └──────────────┘    └──────┬───────┘        │
│                             │                │
│                    ┌────────▼───────┐        │
│                    │   Dispatcher   │        │
│                    │  (tool_router) │        │
│                    └────────┬───────┘        │
│                             │                │
│              ┌──────────────┼──────────────┐ │
│              │              │              │ │
│     ┌────────▼───┐  ┌──────▼─────┐  ┌────▼──────┐
│     │  Schema    │  │  Rate      │  │  Output   │
│     │  Validator │  │  Limiter   │  │  Sanitizer│
│     └────────────┘  └────────────┘  └───────────┘
│                                               │
└───────────────────────────────────────────────┘
```

## Componentes

### Manifest Loader

Carrega `mcp.json` em startup. Valida estrutura. Cacheia em memória.

### Tool Registry

Mapa de tool name → { definition, handler, schema, stability }.

### Dispatcher (tool_router)

Recebe `tools/call`, valida auth, checa rate limit, valida schema, despacha para handler, sanitiza output.

### Schema Validator

Valida input contra JSON Schema usando Ajv (compilado em startup, cacheado).

### Rate Limiter

Token bucket por API key. Configurável via env.

### Output Sanitizer

Filtra PII, trunca para 10KB, remove padrões de prompt injection.
