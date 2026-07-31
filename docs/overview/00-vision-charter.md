# Vision & Charter

## Visão

Um servidor MCP único que conecta qualquer cliente de IA (Claude, Cursor, PLX Agent) ao ecossistema PLX inteiro — tools de espionagem, criação de produto, análise de oferta, e mais — com um contract versionado, seguro e observável.

## Princípios

1. **Contract primeiro.** O que o modelo lê em runtime é a fonte de verdade. Tudo começa em `docs/contract/`.
2. **Segurança não é opcional.** Tools são vetores de prompt injection e exfiltração. O threat model guia cada decisão.
3. **Compatibilidade é contratual.** Com mais de um consumidor, mudar uma tool é mudar um contrato. Versionamento semântico rigoroso.
4. **Documentação viva.** 54 docs em 9 domínios não é burocracia — é a diferença entre um toy e infraestrutura.

## Objetivos

- Expor as capabilities do PLX (Spy, Genius, Type, Play, Creative) como tools MCP
- Permitir que qualquer cliente MCP consuma sem código custom
- Manter auditabilidade: toda chamada de tool é logada e observável
- Escalar para múltiplos consumidores sem breaking changes

## Não-objetivos

- Não ser um orquestrador de agentes (isso é o PLX Agent)
- Não reimplementar o que o MCP spec já cobre
- Não ser um LLM gateway

## Sucesso

- 3+ clientes MCP consumindo o servidor em produção
- Zero breaking changes não-documentados
- Threat model revisado a cada nova tool
