# Consent & Scope Model

> Como o usuário dá consentimento para o que tools podem fazer.

## Princípio

Tools não operam implicitamente. O usuário sabe o que cada tool faz e quais dados ela acessa.

## Scopes

### Scopes de Leitura

| Scope | Permite |
|-------|---------|
| `products:read` | search_products, get_checkout |
| `spy:read` | analyze_spy |
| `metrics:read` | resources plx://metrics/* |
| `resources:read` | Qualquer resource |

### Scopes de Escrita

| Scope | Permite |
|-------|---------|
| `products:write` | create_product, update_product, delete_product |
| `config:write` | update_server_config |

### Scopes de Sistema

| Scope | Permite |
|-------|---------|
| `admin` | Tudo (raro, só maintainer) |

## Consentimento Explícito

Tools com side effects exigem `requires_confirmation: true`. O cliente MCP deve mostrar ao usuário:

```
O agente quer chamar:
  delete_product(product_id="abc123")

Descrição: Deleta um produto permanentemente.

[Permitir] [Permitir sempre] [Negar]
```

## Modelos de Consent

### Conservative (default)

- Toda tool de escrita pede confirmação
- Toda tool que acessa PII pede confirmação
- Primeira chamada de qualquer tool pede confirmação

### Balanced

- Só tools `requires_confirmation: true` pedem
- Tools de leitura auto-aprovadas

### YOLO (não recomendado)

- Nenhuma confirmação
- Risco total

## Auditoria de Consent

Toda decisão de consent é logada:

```json
{
  "event": "consent_decision",
  "tool": "delete_product",
  "decision": "allow_once",
  "user_id": "...",
  "timestamp": "..."
}
```
