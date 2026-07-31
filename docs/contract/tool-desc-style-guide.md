# Tool Description Style Guide

> Como escrever descrições de tools que o modelo entende corretamente.

## Princípios

A descrição da tool é o que o modelo lê pra decidir **se** e **quando** chamar. Uma descrição ruim = tool chamada na hora errada ou nunca.

## Regras

### 1. Comece com um verbo

```diff
- "Produtos da PLX"
+ "Busca produtos no ecossistema PLX"
```

### 2. Diga o que faz E quando usar

```diff
- "Retorna checkout"
+ "Retorna a estrutura completa de um checkout. Use quando precisar analisar oferta, upsell ou downsell de um produto."
```

### 3. Seja específico sobre inputs

```diff
- "query: termo de busca"
+ "query: termo de busca — nicho (ex: 'emagrecimento'), nome do produto, ou palavra-chave"
```

### 4. Não prometa o que não cumpre

Se a tool só retorna dados públicos, não escreva "dados completos".

### 5. Marque side effects

```diff
- "Atualiza produto"
+ "Atualiza um produto existente (MUTAÇÃO — altera dados no PLX)"
```

## Estrutura

```
<verbo> <o que faz>. <quando usar>. <limitações ou notas>.
```

## Exemplos

| Ruim | Bom |
|------|-----|
| "Spy data" | "Retorna inteligência competitiva (ofertas mais acessadas). Use para descobrir tendências de mercado." |
| "Info" | "Busca produtos por nicho, plataforma e faixa de receita." |
| "Criativo" | "Gera avatar de criativo por IA. Retorna URL da imagem." |
