# Claude Desktop Integration

> Como usar o PLX MCP Server com o Claude Desktop.

## Pré-requisitos

- Claude Desktop instalado
- PLX API key

## Configuração

Edite o arquivo de configuração:

**macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
**Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "plx": {
      "command": "node",
      "args": ["/caminho/absoluto/para/plx-mcp-server/dist/index.js"],
      "env": {
        "MCP_TRANSPORT": "stdio",
        "PLX_API_KEY": "sua-key-aqui",
        "LOG_LEVEL": "info"
      }
    }
  }
}
```

## Reiniciar Claude

Após editar o config, reinicie o Claude Desktop completamente (não só reload).

## Verificar

Abra o Claude e diga: "Liste as tools PLX disponíveis."

O Claude deve ver: `search_products`, `get_checkout`, `analyze_spy`.

## Troubleshooting

### Tools não aparecem

1. Verifique o caminho absoluto do `index.js`
2. Verifique que Node está instalado: `node --version`
3. Veja logs: Console.app → Claude → erros de MCP
4. Teste manual: `echo '{"jsonrpc":"2.0","method":"initialize","params":{},"id":1}' | node dist/index.js`

### Tool retorna erro

1. Verifique a API key
2. Veja [error-catalog.md](../contract/error-catalog.md)
3. Veja [troubleshooting.md](troubleshooting.md)

## Recursos

- [MCP docs](https://modelcontextprotocol.io/)
- [Claude Desktop docs](https://docs.anthropic.com/claude-desktop)
