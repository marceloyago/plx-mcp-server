# Tools Reference

> Referência completa de todas as tools expostas pelo PLX MCP Server.

## Convenções

- Nomes: `verb_noun` (snake_case)
- Toda tool tem: `name`, `description`, `inputSchema` (JSON Schema), `outputSchema`
- Descrições seguem o [Tool Description Style Guide](tool-desc-style-guide.md)
- Stability: `experimental` → `beta` → `stable`

---

## search_products

Busca produtos no ecossistema PLX com filtros por nicho, plataforma e métricas.

**Stability:** experimental

### Input Schema

```json
{
  "type": "object",
  "properties": {
    "query": {
      "type": "string",
      "description": "Termo de busca (nicho, nome do produto, palavra-chave)"
    },
    "platform": {
      "type": "string",
      "enum": ["kiwify", "hotmart", "eduzz", "all"],
      "default": "all"
    },
    "min_revenue": {
      "type": "number",
      "description": "Receita mínima estimada (BRL)"
    },
    "limit": {
      "type": "integer",
      "minimum": 1,
      "maximum": 100,
      "default": 20
    }
  },
  "required": ["query"]
}
```

### Output

```json
{
  "products": [
    {
      "id": "string",
      "name": "string",
      "platform": "string",
      "niche": "string",
      "revenue_estimate": "number",
      "checkout_url": "string"
    }
  ],
  "total": "integer"
}
```

---

## get_checkout

Retorna a estrutura completa de um checkout (oferta, upsell, downsell).

**Stability:** experimental

### Input Schema

```json
{
  "type": "object",
  "properties": {
    "product_id": {
      "type": "string",
      "description": "ID do produto"
    },
    "url": {
      "type": "string",
      "description": "URL do checkout (alternativa ao product_id)"
    }
  }
}
```

### Output

```json
{
  "main_offer": {
    "name": "string",
    "price": "number",
    "currency": "BRL"
  },
  "upsells": ["..."],
  "downsells": ["..."],
  "payment_methods": ["string"]
}
```

---

## analyze_spy

Inteligência competitiva: produtos, ofertas e criativos mais acessados.

**Stability:** experimental

### Input Schema

```json
{
  "type": "object",
  "properties": {
    "category": {
      "type": "string",
      "enum": ["checkouts", "products", "creatives", "ads"]
    },
    "period": {
      "type": "string",
      "enum": ["24h", "7d", "30d"],
      "default": "7d"
    },
    "limit": {
      "type": "integer",
      "default": 20
    }
  },
  "required": ["category"]
}
```

### Output

Array de itens da categoria solicitada com métricas de acesso e tendência.
