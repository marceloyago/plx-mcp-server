# ADR-0001: Record Architecture Decisions

**Status:** Accepted
**Data:** 2026-07-24

## Context

Precisamos de um mecanismo para capturar decisões arquiteturais que sobrevivam a trocas de time, passagem de tempo e onboarding de novos contribuidores. Decisões que parecem óbvias hoje não são óbvias em 6 meses.

## Decision

Adotamos Architecture Decision Records (ADRs) no formato de Michael Nygard. Cada ADR é um arquivo markdown neste diretório, numerado sequencialmente.

ADRs são **imutáveis**. Se uma decisão muda, um novo ADR é escrito com status "Superseded" referenciando o anterior.

## Consequences

- Toda decisão arquitetural tem rastro documental
- Novos contribuidores entendem o "porquê" sem adivinhar
- PRs que mudam arquitetura devem referenciar o ADR relevante
- Overhead mínimo (1 arquivo markdown por decisão)
