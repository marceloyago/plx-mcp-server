# Ubiquitous Language

> Vocabulário compartilhado entre devs, docs e código. Se você usa um termo diferente, atualize aqui.

## Termos do Produto

| Termo | Sinônimos | Definição |
|------|-----------|-----------|
| Produto | curso, ebook, app | Item digital vendido no ecossistema PLX |
| Oferta | offer | Estrutura de venda: preço, bump, upsell, downsell |
| Checkout | página de venda | Onde o cliente compra (URL, estrutura, gatilhos) |
| Criativo | creative, anúncio | Material de marketing (imagem, vídeo, copy) |
| Mecanismo | angle, abordagem | O ângulo de venda de um produto |
| Nicho | vertical | Categoria de mercado (ex: emagrecimento, finanças) |

## Termos Técnicos

| Termo | Definição |
|------|-----------|
| Tool | Função callable exposta via MCP |
| Resource | Dado legível exposto via MCP |
| Prompt | Template de prompt reutilizável |
| Contract | O conjunto de tools + resources + prompts + schemas |
| Consumer | Cliente que consome o servidor (Claude, Cursor, PLX Agent) |
| Stability Tier | experimental / beta / stable / deprecated |

## Termos do Ecossistema

| Termo | Definição |
|------|-----------|
| Spy | Inteligência competitiva (ofertas e checkouts mais acessados) |
| Genius | Geração de produto/oferta com IA |
| Type | Criação de funil/chatbot |
| Play | VSL interativa |
| Creative | Criação de avatares e criativos por IA |
| Pages | Criação de landing pages |
| Voice | Clone de voz em escala |
| Tasks | Organização e priorização por IA |

## Regras

1. Código e docs usam **os mesmos termos**
2. Nomes de tools derivam desta linguagem (`analyze_spy`, `get_checkout`)
3. Novo termo? Adiciona aqui antes de usar no código
