# Glossário

Termos ubíquos do ecossistema PLX e do protocolo MCP.

## MCP (Model Context Protocol)

| Termo | Definição |
|------|-----------|
| **MCP Server** | Processo que expõe tools, resources e prompts para clientes MCP |
| **MCP Client** | Aplicação que consome um servidor MCP (Claude Desktop, Cursor, etc) |
| **Tool** | Função callable que o modelo pode invocar (com input schema e output) |
| **Resource** | Dado legível que o modelo pode acessar (arquivo, DB row, API response) |
| **Prompt** | Template reutilizável de prompt que o cliente pode instanciar |
| **Transport** | Camada de comunicação: stdio, SSE, ou streamable HTTP |
| **Capability** | Capacidade declarada pelo server (tools, resources, prompts, sampling) |
| **Manifest** | Documento que descreve as capabilities do server |

## PLX

| Termo | Definição |
|------|-----------|
| **PLX** | Plataforma/ecossistema de produtos digitais |
| **PLX Agent** | Agente autônomo do ecossistema PLX |
| **Spy** | Tool de inteligência competitiva (ofertas, checkouts, criativos) |
| **Genius** | Tool de geração de produto/oferta |
| **Type** | Tool de criação de funil/chatbot |
| **Play** | Tool de VSL interativa |
| **Creative** | Tool de criação de avatares e criativos |

## Stability

| Termo | Definição |
|------|-----------|
| **Experimental** | API pode mudar sem aviso. Não usar em produção. |
| **Beta** | API estável o suficiente pra usar, mas pode ter breaking changes com aviso. |
| **Stable** | API congelada. Breaking changes só em major version. |
| **Deprecated** | API ainda funciona mas será removida. Migrar urgente. |
