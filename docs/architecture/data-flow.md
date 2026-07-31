# Data Flow

> Como os dados fluem pelo servidor em uma chamada de tool.

## Fluxo: tools/call

```
Cliente MCP
    │
    │  tools/call { name: "search_products", arguments: { query: "finanças" } }
    ▼
┌─────────────┐
│  Transport   │  Recebe JSON-RPC
│  (stdio/HTTP)│
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Auth        │  Valida API key / OAuth token
│  Middleware  │  → PLX_100 se inválido
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Rate        │  Token bucket check
│  Limiter     │  → PLX_103 se excedido
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Schema      │  Valida arguments contra JSON Schema
│  Validator   │  → PLX_001 se inválido
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Tool        │  Despacha para handler da tool
│  Handler     │  (search_products.handler)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  PLX API     │  GET /api/products?query=finanças
│  Client      │  (HTTP com API key)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Output      │  Sanitiza: remove PII, trunca 10KB,
│  Sanitizer   │  filtra prompt injection
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Audit       │  Log: tool, client, duration, success
│  Logger      │  (sem PII, sem output)
└──────┬──────┘
       │
       ▼
Cliente MCP
    │
    │  result: { products: [...] }
    ▼
```

## Fluxo: resources/read

```
Cliente → Transport → Auth → Resource Provider → (cache ou PLX API) → Output Sanitizer → Audit → Cliente
```

## Fluxo: prompts/get

```
Cliente → Transport → Auth → Prompt Library → Template Render → Cliente
```

## Estados de Erro

Em qualquer ponto do fluxo, se algo falha:

```
Componente falha → Error envelope (PLX_xxx) → Audit Logger → Cliente
```

O erro nunca passa direto — sempre pelo envelope padronizado do [error-catalog.md](../contract/error-catalog.md).
