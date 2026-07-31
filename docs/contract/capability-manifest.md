# Capability Manifest

> O que este servidor MCP declara que sabe fazer. O primeiro documento que qualquer cliente MCP lê.

## Capacidades Declaradas

| Capacidade | Status | Descrição |
|------------|--------|-----------|
| **tools** | experimental | 3 tools iniciais: search_products, get_checkout, analyze_spy |
| **resources** | experimental | 2 resources: featured products, metrics summary |
| **prompts** | experimental | 1 prompt: analyze_offer |
| **logging** | stable | Logs estruturados JSON |
| **sampling** | planejado | Ainda não implementado |

## Transportes Suportados

| Transporte | Status | Uso |
|------------|--------|-----|
| **stdio** | experimental | Claude Desktop, uso local |
| **SSE** | planejado | Claude Desktop remoto, web clients |
| **Streamable HTTP** | planejado | Deploy em produção, proxies |

## Como Declarar no Cliente

### Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "plx": {
      "command": "node",
      "args": ["/path/to/plx-mcp-server/index.js"],
      "env": {
        "PLX_API_KEY": "sua-key"
      }
    }
  }
}
```

### Claude Code

```json
{
  "mcpServers": {
    "plx": {
      "type": "stdio",
      "command": "node",
      "args": ["/path/to/plx-mcp-server/index.js"]
    }
  }
}
```

## Versionamento do Manifest

O manifest segue [versionamento semântico](../lifecycle/versioning-policy.md):
- **MAJOR**: breaking change no contract (tool removida, schema incompatível)
- **MINOR**: nova tool/resource/prompt (aditivo)
- **PATCH**: fix de descrição, metadata, bug

O `mcp.json` na raiz do repo é a fonte de verdade. O servidor lê esse arquivo em runtime.
