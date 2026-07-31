# Deployment

> Como fazer deploy do PLX MCP Server.

## Modos de Deploy

### 1. Local (stdio) — Padrão

O servidor roda como processo filho do cliente MCP (Claude Desktop). Sem deploy necessário.

```json
{
  "mcpServers": {
    "plx": {
      "command": "node",
      "args": ["/path/to/plx-mcp-server/index.js"]
    }
  }
}
```

### 2. Servidor (SSE / Streamable HTTP) — Produção

Para deploy em VPS/LXC/Cloud:

```bash
# Build
bun run build

# Start
NODE_ENV=production node dist/index.js --transport http --port 37778
```

### 3. Docker

```dockerfile
FROM node:22-slim
WORKDIR /app
COPY package*.json ./
RUN npm ci --production
COPY . .
RUN npm run build
EXPOSE 37778
CMD ["node", "dist/index.js", "--transport", "http", "--port", "37778"]
```

```bash
docker build -t plx-mcp-server .
docker run -p 37778:37778 --env-file .env plx-mcp-server
```

## Checklist Pré-Deploy

- [ ] `MCP_AUTH_MODE` ≠ `none` (API key ou OAuth2)
- [ ] TLS ativo (terminado via reverse proxy ou cert nativo)
- [ ] Rate limiting configurado
- [ ] Logs estruturados (JSON) habilitados
- [ ] Telemetria opt-in configurada
- [ ] [SLOs](slo-sla.md) definidos
- [ ] [Runbook de incident response](runbooks/incident-response.md) acessível

## Reverse Proxy (nginx)

```nginx
location /mcp {
    proxy_pass http://127.0.0.1:37778;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
}
```
