# Quickstart

## 1. Clone

```bash
git clone https://github.com/marceloyago/plx-mcp-server.git
cd plx-mcp-server
```

## 2. Configure

```bash
cp .env.example .env
# Edite .env com sua PLX_API_KEY
```

## 3. Configure no seu cliente MCP

### Claude Desktop

Edite `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "plx": {
      "command": "node",
      "args": ["/caminho/absoluto/para/plx-mcp-server/index.js"],
      "env": {
        "PLX_API_KEY": "sua-key-aqui"
      }
    }
  }
}
```

Reinicie o Claude Desktop. Você verá as tools PLX disponíveis.

### Claude Code

```bash
claude mcp add plx -- node /caminho/absoluto/para/plx-mcp-server/index.js
```

### PLX Agent

Veja [docs/integration/plx-agent.md](../integration/plx-agent.md).

## 4. Teste

Abra o Claude e pergunte: "Quais produtos estão em alta na PLX?"

O modelo deve chamar `search_products` ou ler o resource `plx://products/featured`.

## Próximos Passos

- [Tools Reference](../contract/tools-reference.md) — conheça todas as tools
- [Architecture](../architecture/system-design.md) — entenda o design
- [Security](../security/threat-model.md) — entenda os riscos
