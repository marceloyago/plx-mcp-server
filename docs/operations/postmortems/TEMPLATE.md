# Postmortem Template

> Use este template após incidentes SEV-1 e SEV-2.

## Copie este template

```
File: YYYY-MM-DD-brief-description.md
```

---

# Postmortem: [Título do Incidente]

**Data:** YYYY-MM-DD
**Severidade:** SEV-X
**Duração:** Xh Ymin
**Autor:** @pessoa

## Resumo

[1-2 frases descrevendo o que aconteceu, sem jargão]

## Timeline

| Hora (UTC) | Evento |
|------------|--------|
| 12:00 | Alerta disparou |
| 12:02 | On-call confirmou incidente |
| 12:05 | Restart executado |
| 12:10 | Servidor restaurado |

## Impacto

- **Usuários afetados:** X
- **Tools indisponíveis:** X de Y
- **Duração do downtime:** Xmin
- **Dados perdidos:** Nenhum / [descrição]

## Causa Raiz

[O que realmente aconteceu. Não o sintoma — a causa.]

## Fatores Contribuintes

1. [Fator 1]
2. [Fator 2]

## O que funcionou bem

- [Coisa que ajudou a resolver rápido]

## O que funcionou mal

- [Coisa que atrapalhou]

## Action Items

| # | Ação | Owner | Prazo | Status |
|---|------|-------|-------|--------|
| 1 | [Ação corretiva] | @pessoa | YYYY-MM-DD | Open |
| 2 | [Melhoria de monitoramento] | @pessoa | YYYY-MM-DD | Open |
| 3 | [Atualizar runbook] | @pessoa | YYYY-MM-DD | Open |

## Lições

[1-2 frases sobre o que aprendemos]

---

## Regras do Postmortem

1. **Blameless** — foco no sistema, não nas pessoas
2. **Factual** — só fatos, sem especulação
3. **Action-oriented** — todo item tem owner e prazo
4. **Dentro de 48h** — enquanto a memória está fresca
5. **Compartilhado** — postar no canal de engenharia
