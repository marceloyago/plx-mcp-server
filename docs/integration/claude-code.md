# Claude Code Integration

> Como usar o PLX MCP Server com o Claude Code (CLI).

## Instalação

```bash
# Via CLI
claude mcp add plx -- node /caminho/absoluto/para/plx-mcp-server/dist/index.js

# Ou via config
claude mcp add plx --env PLX_API_KEY=sua-key -- node /caminho/index.js
```

## Verificar

```bash
claude mcp list
# Deve mostrar: plx (stdio)
```

## Uso

Dentro do Claude Code, o agente tem acesso às tools PLX:

```
> Quais produtos tão em alta?
[Agent calls search_products]
```

## Configuração Avançada

### Arquivo de Config

`.claude/config.json` no projeto:

```json
{
  "mcpServers": {
    "plx": {
      "type": "stdio",
      "command": "node",
      "args": ["./node_modules/plx-mcp-server/dist/index.js"],
      "env": {
        "PLX_API_KEY": "${PLX_API_KEY}"
      }
    }
  }
}
```

### Scopes

```bash
# Permitir só leitura
claude mcp add plx --env MCP_SCOPES=products:read,spy:read -- node index.js
```

## Troubleshooting

Veja [troubleshooting.md](troubleshooting.md) ou rode:

```bash
claude mcp test plx
```
