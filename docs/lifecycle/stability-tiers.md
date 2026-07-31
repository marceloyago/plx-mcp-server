# Stability Tiers

> Nem toda tool nasce pronta pra produção. Definimos tiers de maturidade.

## Tiers

### experimental

- API pode mudar sem aviso
- Schema não congelado
- Pode ser removida
- **Não usar em produção**

```json
{
  "name": "search_products",
  "stability": "experimental"
}
```

### beta

- API estável o suficiente pra usar
- Breaking changes possível mas com aviso (2 releases)
- Schema basicamente congelado
- Feedback ativo sendo coletado

### stable

- API congelada
- Breaking changes só em MAJOR version
- Cobertura de testes completa
- Golden dataset atualizado
- Pronto pra produção

### deprecated

- Ainda funciona mas será removida
- Mensagem de deprecation retornada
- Migração documentada
- Ver [deprecation-policy.md](deprecation-policy.md)

## Matriz de Transição

```
experimental → beta → stable
                 ↓
             deprecated → removida (MAJOR)
```

## Critérios de Promoção

| De → Para | Critério |
|-----------|----------|
| experimental → beta | Usada por >1 consumidor, schema validado, 1 release sem breaking |
| beta → stable | Golden dataset passa, eval score > 0.9, docs completas, threat model revisado |
| * → deprecated | Substituída por nova tool, ou não mais mantida |

## Versionamento do Tier

O tier é declarado no manifest (`mcp.json`) e reportado em `tools/list`. Clientes podem filtrar tools por tier.
