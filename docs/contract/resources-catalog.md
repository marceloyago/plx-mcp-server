# Resources Catalog

> Catálogo de resources expostos pelo PLX MCP Server.

## O que são Resources

Resources são dados legíveis que o modelo pode acessar via URI. Diferente de tools (que são funções), resources são dados estáticos ou dinâmicos.

## Resources Disponíveis

### plx://products/featured

Produtos em alta no momento.

```json
{
  "uri": "plx://products/featured",
  "mimeType": "application/json",
  "description": "Produtos em alta (top 20) com métricas de tendência"
}
```

### plx://metrics/summary

Resumo de métricas do ecossistema PLX.

```json
{
  "uri": "plx://metrics/summary",
  "mimeType": "application/json",
  "description": "Métricas agregadas: volume, nichos quentes, tendências"
}
```

### plx://spy/digest/{period}

Digest de inteligência competitiva.

```json
{
  "uri": "plx://spy/digest/7d",
  "mimeType": "application/json",
  "description": "Top checkouts, produtos e criativos do período"
}
```

## Convenções de URI

```
plx://<category>/<resource>[/<param>]
```

| Categoria | Descrição |
|-----------|-----------|
| `products` | Dados de produtos |
| `metrics` | Métricas agregadas |
| `spy` | Inteligência competitiva |
| `config` | Configuração (read-only) |

## Acesso

Resources podem ser lidos via `resources/read`:

```json
{
  "method": "resources/read",
  "params": {
    "uri": "plx://products/featured"
  }
}
```

## Scopes

Resources herdam scopes da categoria:
- `plx://products/*` requer `products:read`
- `plx://spy/*` requer `spy:read`
- `plx://metrics/*` requer `metrics:read`
