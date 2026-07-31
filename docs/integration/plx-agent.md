# PLX Agent Integration

> Como usar o PLX MCP Server dentro do PLX Agent (Hermes-based).

## Visão

O PLX Agent consome o MCP Server via stdio como qualquer outro cliente. A vantagem é que o PLX Agent já entende o ecossistema e pode orquestrar múltiplas tools em sequência.

## Configuração

No config do Hermes (ou PLX Agent):

```yaml
# config.yaml
mcp_servers:
  plx:
    command: node
    args:
      - /opt/plx/plx-mcp-server/dist/index.js
    env:
      PLX_API_KEY: ${PLX_API_KEY}
      MCP_TRANSPORT: stdio
      LOG_LEVEL: info
    toolsets:
      - web
      - terminal
```

## Skills PLX

O PLX Agent pode combinar tools MCP com skills nativas:

```
Skill: analyze_competition
  1. MCP: analyze_spy(category=checkouts, period=7d)
  2. MCP: search_products(query=top_niche)
  3. Terminal: curl data enrichment
  4. Skill: generate_report
```

## Multi-Tool Orchestration

O PLX Agent orquestra chains de tools:

```
User: "Cria uma oferta pro nicho de finanças"

PLX Agent executa:
  1. analyze_spy(category=products, period=30d)  → identifica tendências
  2. search_products(query=finanças)              → vê concorrentes
  3. get_checkout(product_id=top_result)          → analisa estrutura
  4. [Agent reasoning] → gera proposta de oferta
```

## Auth

O PLX Agent injeta a PLX API key automaticamente do vault de credenciais. Não precisa `.env` manual.

## Observabilidade

O PLX Agent registra cada chamada MCP no seu sistema de auditoria, integrado com o audit log do MCP Server.
