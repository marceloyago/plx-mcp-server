# Migration Guide: v0.x → v1.0

> Como migrar quando o PLX MCP Server chegar na v1.0.

## Visão Geral

A v1.0 congela o contract. Tools marcadas como `stable` terão backward compatibility garantida até a v2.0.

## Antes de Migrar

1. Verifique a versão atual do seu cliente: `curl http://server/version`
2. Leia o [CHANGELOG](../../CHANGELOG.md) entre sua versão e v1.0
3. Teste em staging antes de produção

## Mudanças Breaking na v1.0

### 1. Tools renomeadas

| v0.x | v1.0 |
|------|------|
| `search` | `search_products` |
| `checkout` | `get_checkout` |
| `spy` | `analyze_spy` |

### 2. Schemas normalizados

Todas as tools usam snake_case consistente. v0.x tinha camelCase residual.

### 3. Error codes padronizados

Erros agora seguem o [error-catalog.md](../contract/error-catalog.md). Codes mudaram:

| v0.x | v1.0 |
|------|------|
| `INVALID_INPUT` | `PLX_001` |
| `UNAUTHORIZED` | `PLX_100` |
| `NOT_FOUND` | `PLX_200` |

## Passo a Passo

### Claude Desktop

```json
// v0.x
{
  "mcpServers": {
    "plx": {
      "command": "node",
      "args": ["...v0.x/index.js"]
    }
  }
}
```

```json
// v1.0
{
  "mcpServers": {
    "plx": {
      "command": "node",
      "args": ["...v1.0/index.js"],
      "env": {
        "MCP_AUTH_MODE": "api-key",
        "PLX_API_KEY": "sua-key"
      }
    }
  }
}
```

### Claude Code

```bash
# Remover versão antiga
claude mcp remove plx

# Adicionar v1.0
claude mcp add plx -- node /path/to/v1.0/index.js
```

## Ferramenta de Migração

```bash
plx-mcp-server migrate --from 0.1 --to 1.0
```

Verifica config, tools em uso, e aponta o que mudou.

## FAQ da Migração

**Minha tool favorita foi removida?**
Veja [deprecation-policy.md](deprecation-policy.md). Tools deprecated têm equivalente na v1.0.

**Os prompts mudaram?**
Sim. `analyze_offer` agora requer `checkout_url` em vez de `product_id`.

**Recursos (resources) mudaram?**
URIs normalizadas: `plx://featured` → `plx://products/featured`.
