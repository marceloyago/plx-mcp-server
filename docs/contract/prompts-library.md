# Prompts Library

> Templates de prompt reutilizáveis expostos pelo servidor.

## O que são Prompts MCP

Prompts são templates reutilizáveis que o cliente pode instanciar. Diferente de tools (funções), prompts geram texto estruturado para o modelo.

## Prompts Disponíveis

### analyze_offer

Analisa uma oferta e sugere melhorias.

```json
{
  "name": "analyze_offer",
  "description": "Analisa uma oferta e sugere melhorias de estrutura e copy.",
  "arguments": [
    {
      "name": "checkout_url",
      "description": "URL do checkout a analisar",
      "required": true
    },
    {
      "name": "focus",
      "description": "Foco da análise: structure, copy, pricing, upsell",
      "default": "structure"
    }
  ]
}
```

**Output:** Prompt estruturado com contexto da oferta + instruções de análise.

### generate_angles

Gera ângulos de venda para um produto.

```json
{
  "name": "generate_angles",
  "description": "Gera 5 ângulos de venda baseados no nicho e concorrência.",
  "arguments": [
    {
      "name": "niche",
      "description": "Nicho do produto",
      "required": true
    },
    {
      "name": "product_name",
      "description": "Nome do produto (opcional)"
    }
  ]
}
```

### spy_report

Gera relatório de inteligência competitiva.

```json
{
  "name": "spy_report",
  "description": "Gera relatório de inteligência competitiva formatado.",
  "arguments": [
    {
      "name": "category",
      "description": "checkouts, products, creatives",
      "required": true
    },
    {
      "name": "period",
      "description": "24h, 7d, 30d",
      "default": "7d"
    }
  ]
}
```

## Estrutura de um Prompt

```yaml
name: <unique-name>
description: <descrição que o modelo lê>
arguments:
  - name: <param>
    description: <descrição do param>
    required: true|false
    default: <valor>
template: |
  <texto do prompt com {{argumentos}}>
```

## Versionamento

Prompts são parte do contract. Mudar arguments é breaking change.
