# ADR-0003: Auth Model — API Key + OAuth2

**Status:** Accepted
**Data:** 2026-07-24

## Context

Precisamos de autenticação para o servidor MCP. Diferentes cenários exigem diferentes modelos: uso local (Claude Desktop), deploy em servidor, e integração com PLX Agent.

## Decision

Suportar dois modos de auth:

1. **API Key** — para uso local e dev. Simples, uma string no `.env`.
2. **OAuth2** — para deploy e múltiplos usuários. Flow authorization code.

No v0.1, o modo padrão é `none` (dev). Em produção, API key ou OAuth2.

## Rationale

- API Key cobre 90% dos casos de uso local
- OAuth2 é necessário para deploy multi-usuário e PLX Agent
- Não inventar esquema custom — seguir o que MCP e OAuth2 já definem
- `none` em dev porque fricção mata adoção

## Consequences

- Positivo: Flexível pra todos os cenários
- Positivo: Devs começam em 2 minutos (modo `none`)
- Negativo: Dois caminhos de auth pra manter
- Negativo: Modo `none` só é seguro em máquina local isolada
