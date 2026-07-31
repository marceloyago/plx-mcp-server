# Cookbook

> Receitas práticas: como resolver problemas reais com o PLX MCP Server.

## Receitas

### 1. Descobrir produtos bombando num nicho

```
Prompt: "Quais produtos de emagrecimento estão bombando na Kiwify?"

Tools usadas: search_products(query="emagrecimento", platform="kiwify")
```

### 2. Analisar a oferta de um concorrente

```
Prompt: "Analisa o checkout do produto XYZ"

Tools usadas: get_checkout(product_id="XYZ")
```

### 3. Inteligência competitiva semanal

```
Prompt: "Me dá um relatório dos checkouts mais acessados essa semana"

Tools usadas: analyze_spy(category="checkouts", period="7d")
```

### 4. Encontrar ângulos de criativo

```
Prompt: "Quais criativos tão performando melhor agora?"

Tools usadas: analyze_spy(category="creatives", period="7d")
```

### 5. Validar nicho antes de criar produto

```
Prompt: "Vale a pena criar um produto de IA para freelancers?"

Tools usadas:
  1. search_products(query="IA freelancers")
  2. analyze_spy(category="products", period="30d")
  3. get_checkout(top_result_id)
```

## Contribuindo com Receitas

Abra um PR adicionando sua receita aqui. Inclua:
- Cenário (qual problema resolve)
- Prompt usado
- Tools chamadas
- Output esperado
