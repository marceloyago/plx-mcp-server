# Auth: Authentication & Authorization

> Como autenticamos e autorizamos chamadas de tools.

## Modos de Auth

### 1. `none` (Desenvolvimento)

Sem auth. Só usar em máquina local isolada. Nunca em deploy.

### 2. `api-key` (Padrão)

Uma API key no header `Authorization: Bearer <key>` ou variável de ambiente.

```bash
PLX_API_KEY=plx_xxxxxxxxxxxxx
```

O servidor valida a key contra a PLX API. Se inválida → `PLX_100`.

### 3. `oauth2` (Produção/Multi-usuário)

Flow authorization code (PKCE). Tokens JWT.

```
Cliente → Authorize → PLX Identity → Token → MCP Server
```

- Access token: 1h expiry
- Refresh token: 30 dias
- Scopes: `tools:read`, `tools:write`, `resources:read`

## Authorization (RBAC)

Cada tool declara o scope mínimo necessário:

```json
{
  "name": "search_products",
  "required_scopes": ["tools:read"]
}
```

```json
{
  "name": "delete_product",
  "required_scopes": ["tools:write"],
  "requires_confirmation": true
}
```

Tool chamada sem scope suficiente → `PLX_102`.

## Auditoria

Toda chamada de tool é logada com:

```json
{
  "timestamp": "...",
  "client_id": "...",
  "user_id": "...",
  "tool": "search_products",
  "scopes_present": ["tools:read"],
  "success": true
}
```

Veja [consent-scope-model.md](consent-scope-model.md) para detalhes de consentimento.
