# Onboarding

> Como um novo contribuidor entra no projeto e começa a ser produtivo.

## Dia 1 — Ambientação (2h)

### Leituras Obrigatórias

1. [README](../../README.md) — visão geral
2. [Vision & Charter](../overview/00-vision-charter.md) — princípios e objetivos
3. [Quickstart](../overview/01-quickstart.md) — rodar local
4. [Tools Reference](../contract/tools-reference.md) — conhecer o contract
5. [Ubiquitous Language](../overview/02-ubiquitous-language.md) — vocabulário

### Setup

```bash
git clone https://github.com/marceloyago/plx-mcp-server.git
cd plx-mcp-server
cp .env.example .env
# Preencha PLX_API_KEY
```

## Dia 2-3 — Primeira Contribuição

1. Escolha uma issue com tag `good-first-issue`
2. Leia o [CONTRIBUTING.md](../../CONTRIBUTING.md)
3. Faça fork + branch
4. Abra PR pequeno e focado

## Semana 1 — Profundidade

- [System Design](../architecture/system-design.md) — entenda a arquitetura
- [ADRs](../architecture/adr/README.md) — entenda as decisões
- [Threat Model](../security/threat-model.md) — entenda os riscos
- [Versioning Policy](../lifecycle/versioning-policy.md) — entenda o contract

## Para Maintainers

Se você vai ser maintainer (review/approve PRs):

1. Leia TODOS os ADRs
2. Leia o [Decision Log](decision-log.md)
3. Familiarize-se com o [CODEOWNERS](../../CODEOWNERS)
4. Entenda o [Stability Tiers](../lifecycle/stability-tiers.md)

## Canal de Dúvidas

- GitHub Discussions: perguntas técnicas
- GitHub Issues: bugs e features
- Discord #plx-mcp: conversa rápida
