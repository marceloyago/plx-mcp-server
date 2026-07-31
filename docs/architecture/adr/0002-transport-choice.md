# ADR-0002: Transport — stdio como padrão

**Status:** Accepted
**Data:** 2026-07-24

## Context

MCP suporta múltiplos transports (stdio, SSE, streamable HTTP). Precisamos escolher um padrão para o v0.1 que maximize compatibilidade e minimize complexidade.

## Decision

**stdio como transporte padrão.** SSE e streamable HTTP serão adicionados em versões futuras.

## Rationale

- Claude Desktop (maior base de usuários MCP) usa stdio nativamente
- stdio não exige infraestrutura de rede — zero configuração
- Segurança: processo local, sem exposição de porta
- SSE/HTTP exigem deploy, TLS, e autenticação de rede — complexidade desnecessária no v0.1

## Consequences

- Positivo: Quickstart de 2 minutos, zero rede
- Positivo: Compatível com todos os clientes MCP desktop
- Negativo: Não suporta clients remotos (ainda)
- Negativo: Não suporta múltiplos clients simultâneos (ainda)
