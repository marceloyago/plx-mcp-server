# System Design

## Visão Geral

```
┌─────────────────┐     MCP (stdio/SSE/HTTP)     ┌──────────────────┐
│   MCP Client    │ ◄──────────────────────────► │  PLX MCP Server  │
│ (Claude/Cursor) │     JSON-RPC 2.0             │                  │
└─────────────────┘                               └────────┬─────────┘
                                                           │
                                                  ┌────────▼─────────┐
                                                  │   PLX API Layer  │
                                                  │ (Spy, Genius,    │
                                                  │  Type, Play...)  │
                                                  └────────┬─────────┘
                                                           │
                                                  ┌────────▼─────────┐
                                                  │  PLX Platform    │
                                                  └──────────────────┘
```

## Componentes

### 1. Transport Layer
Recebe JSON-RPC via stdio/SSE/HTTP e despacha para o handler.

### 2. Tool Registry
Carrega `mcp.json` em runtime. Cada tool tem: name, description, schema, handler.

### 3. Resource Provider
Serve dados estáticos e dinâmicos via URIs `plx://`.

### 4. Prompt Library
Templates de prompt versionados.

### 5. Auth Middleware
Valida API key / OAuth token antes de despachar tools.

### 6. PLX API Client
Cliente HTTP que fala com a PLX Platform (Spy, Genius, etc).

### 7. Audit Logger
Registra toda chamada de tool: quem, quando, qual, input (sanitizado), resultado.

## Fluxo de uma Tool Call

1. Cliente envia `tools/call` com `{ name: "search_products", arguments: {...} }`
2. Auth middleware valida credenciais
3. Rate limiter checa limites
4. Tool registry despacha para handler
5. Handler chama PLX API Client
6. Output é sanitizado e validado contra outputSchema
7. Audit logger registra a chamada
8. Resultado retorna ao cliente

## Decisões

Veja os [ADRs](adr/) para decisões arquiteturais detalhadas.
