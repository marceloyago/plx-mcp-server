# Error Catalog

> Catálogo de erros padronizados que o servidor MCP retorna.

## Formato

Todo erro segue este envelope:

```json
{
  "error": {
    "code": "PLX_001",
    "message": "Descrição legível do erro",
    "details": {},
    "retryable": false
  }
}
```

## Códigos

### PLX_0xx — Erros de Cliente

| Code | Descrição | Retryable |
|------|-----------|-----------|
| `PLX_001` | Input inválido — schema validation falhou | Não |
| `PLX_002` | Parâmetro obrigatório ausente | Não |
| `PLX_003` | Tipo de dado incorreto | Não |
| `PLX_004` | Valor fora do range permitido | Não |

### PLX_1xx — Erros de Auth

| Code | Descrição | Retryable |
|------|-----------|-----------|
| `PLX_100` | Não autenticado — token/API key ausente | Não |
| `PLX_101` | Token expirado | Sim (renovar) |
| `PLX_102` | Permissão insuficiente para esta tool | Não |
| `PLX_103` | Rate limit excedido | Sim (backoff) |

### PLX_2xx — Erros de PLX API

| Code | Descrição | Retryable |
|------|-----------|-----------|
| `PLX_200` | Produto não encontrado | Não |
| `PLX_201` | Checkout indisponível | Sim |
| `PLX_202` | Spy data temporariamente indisponível | Sim |
| `PLX_203` | Timeout da API PLX | Sim |

### PLX_9xx — Erros Internos

| Code | Descrição | Retryable |
|------|-----------|-----------|
| `PLX_900` | Erro interno inesperado | Sim |
| `PLX_901` | Dependência indisponível | Sim |
| `PLX_902` | Configuração inválida | Não |

## Convenção de Retry

Clientes devem aplicar backoff exponencial em erros marcados `retryable: true`:
- Tentativa 1: imediato
- Tentativa 2: +1s
- Tentativa 3: +2s
- Tentativa 4: +4s
- Máximo: 5 tentativas
