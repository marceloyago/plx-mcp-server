# Eval Harness

> Como avaliamos se o servidor MCP está realmente funcionando — não só rodando, mas útil.

## O Problema

Unit e integration tests verificam que as tools executam sem erro. Mas a pergunta real é: **um agente de IA consegue usar estas tools pra resolver um problema?**

O eval harness responde isso.

## Estrutura

### 1. Tarefas (Tasks)

Cada tarefa é um cenário real que um usuário poderia pedir ao agente:

```yaml
- id: search-001
  prompt: "Quais produtos de emagrecimento tão bombando?"
  expected_tools:
    - search_products
  expected_result_contains:
    - "products"
  success_criteria: "Retorna lista de produtos de emagrecimento"
```

### 2. Golden Dataset

Conjunto de tarefas com outputs esperados. Veja [golden-dataset.md](golden-dataset.md).

### 3. Runner

```
Prompt → [MCP Client + LLM] → tools/call → [MCP Server] → output → [LLM Judge] → Score
```

O runner:
1. Envia o prompt pra um LLM (judge) com acesso às tools MCP
2. Observa quais tools são chamadas
3. Compara com o esperado (tools corretas? resultado correto?)
4. Atribui score

### 4. Métricas

| Métrica | Descrição |
|---------|-----------|
| **Tool Selection Accuracy** | Tool certa foi chamada? |
| **Tool Input Accuracy** | Argumentos corretos? |
| **Task Completion** | Resultado final resolve o problema? |
| **Efficiency** | Quantas calls desnecessárias? |
| **Latency** | Tempo total da tarefa |

### 5. Scoring

```
Score = (tool_accuracy * 0.3) + (input_accuracy * 0.3) + (completion * 0.4)
```

- **>0.9**: Excelente
- **0.7-0.9**: Aceitável
- **<0.7**: Regressão — investigar

## CI/CD

O eval harness roda a cada PR que toca `docs/contract/` ou código de tools. Score < 0.7 bloqueia merge.
