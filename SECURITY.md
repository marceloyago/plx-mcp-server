# Política de Segurança

## Reportando uma Vulnerabilidade

NÃO abra uma issue pública para vulnerabilidades de segurança.

Envie um email para: security@plx.dev (ou DM direto ao maintainer)

Inclua:
- Descrição do problema
- Passos para reproduzir
- Impacto potencial
- Sugestão de correção (se houver)

**Tempo de resposta:** até 72h.

## Escopo

Em um servidor MCP, segurança é crítica porque as **tools são vetores de injeção e exfiltração**. As principais superfícies de ataque:

1. **Prompt injection** — input do usuário ou de recursos externos manipulando o comportamento da tool
2. **Exfiltração de dados** — tools com acesso a dados sensíveis enviando dados para destinos não autorizados
3. **Confused deputy** — tool executando ação privilegiada em nome de um contexto não autorizado

Veja [docs/security/threat-model.md](docs/security/threat-model.md) para o threat model completo.
