# Transport Spec

> Como o servidor MCP se comunica com clientes.

## Transports Suportados

### 1. stdio (padrão)

Comunicação via stdin/stdout. Usado por Claude Desktop e uso local.

**Configuração:**
```json
{
  "mcpServers": {
    "plx": {
      "command": "node",
      "args": ["index.js"]
    }
  }
}
```

**Vantagens:** simples, zero rede, seguro (processo local).

### 2. SSE (Server-Sent Events) — planejado

Comunicação via HTTP + SSE para clients remotos.

**Endpoint:** `GET /sse` (stream) + `POST /messages` (requests)

### 3. Streamable HTTP — planejado

HTTP bidirecional para produção e proxies.

**Endpoint:** `POST /mcp`

## Protocolo MCP

Independente do transporte, o protocolo segue a [spec MCP](https://modelcontextprotocol.io/):
- **JSON-RPC 2.0** sobre o transporte
- **initialize** → **initialized** handshake
- **tools/list**, **tools/call**
- **resources/list**, **resources/read**
- **prompts/list**, **prompts/get**

## Versão do Protocolo

| Versão MCP | Suportada |
|------------|-----------|
| 2024-11-05 | Sim |
| 2025-03-26 | Sim |
| latest | Sim |

Veja [compatibility-matrix.md](compatibility-matrix.md) para detalhes por cliente.
