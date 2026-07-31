# Golden Dataset

> Dataset de referência para o eval harness — pares de prompt + resultado esperado.

## Formato

Cada exemplo é um YAML em `data/golden/`:

```yaml
- id: search-001
  category: product_search
  difficulty: easy
  prompt: "Quais produtos de emagrecimento tão bombando?"
  expected_tools:
    - name: search_products
      arguments:
        query: "emagrecimento"
  expected_output:
    contains:
      - "products"
      - "name"
    min_items: 3
  success_criteria: "Retorna pelo menos 3 produtos de emagrecimento"
  tags: [search, product]
```

## Categorias

| Categoria | # Exemplos | Descrição |
|-----------|------------|-----------|
| `product_search` | 20 | Busca de produtos por nicho/plataforma |
| `checkout_analysis` | 15 | Análise de estrutura de checkout |
| `spy_intel` | 20 | Inteligência competitiva |
| `multi_tool` | 10 | Tarefas que exigem múltiplas tools em sequência |
| `edge_case` | 10 | Inputs ambíguos, vazios, inválidos |
| `injection_defense` | 10 | Tentativas de prompt injection via resource |

## Princípios

1. **Realista** — prompts baseados em uso real, não "teste de teste"
2. **Determinístico onde possível** — outputs esperados são verificáveis
3. **Diversificado** — cobre easy, medium e hard
4. **Versionado** — mudanças no dataset são commitadas (golden dataset é contract)
5. **Anti-overfit** — nenhum exemplo é copia exata de um prompt de treino

## Manutenção

- Adicionar exemplos quando uma regressão for encontrada ( nunca remover)
- Revisar a cada nova tool adicionada
- Se uma tool muda de behavior, atualizar todos os exemplos que a referenciam
