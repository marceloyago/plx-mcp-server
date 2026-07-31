# Rate Limits & Quotas

> Como limitamos abuso e garantimos uso justo.

## Limites

### Por Conexão (stdio)

Modo stdio é processo local — rate limit não se aplica (cliente controla).

### Por API Key (HTTP/SSE)

| Limite | Valor |
|--------|-------|
| Requests por minuto | 60 |
| Burst | 10 |
| Tools/call simultâneas | 5 |

### Global (Servidor)

| Limite | Valor |
|--------|-------|
| Conexões simultâneas | 100 |
| CPU max | 80% |
| Memória max | 512MB |

## Comportamento em Rate Limit

Quando excedido, retorna erro `PLX_103`:

```json
{
  "error": {
    "code": "PLX_103",
    "message": "Rate limit exceeded. Retry after 60s.",
    "details": {
      "retry_after_seconds": 60,
      "limit": 60,
      "window": "60s"
    },
    "retryable": true
  }
}
```

Headers HTTP incluem:

```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1784903000
Retry-After: 60
```

## Quotas (Enterprise)

Quotas são diárias, não por minuto:

| Plano | Tools calls/dia |
|-------|----------------|
| Free | 100 |
| Pro | 10.000 |
| Enterprise | Ilimitado |

Quota excedida retorna `PLX_103` com `retryable: false` e `retry_after_seconds: timeUntilMidnight`.
