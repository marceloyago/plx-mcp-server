# Decision Log

> Registro de decisões de produto e projeto (não-arquiteturais). Para decisões técnicas, use ADRs.

## Formato

```
## YYYY-MM-DD — Título da Decisão
- **Decidido por:** @pessoa
- **Context:** Por que precisávamos decidir?
- **Decision:** O que decidimos?
- **Alternativas consideradas:**
```

## Entradas

### 2026-07-24 — Documentation Suite Fellow-Level

- **Decidido por:** MaYa
- **Context:** Projeto MCP server precisava de documentação profissional desde o dia 1, não improvisada.
- **Decision:** Adotar blueprint de 54 docs em 9 domínios (contract, lifecycle, overview, security, integration, architecture, quality, governance, operations).
- **Alternativas consideradas:** README-only (insuficiente), docs/ flat sem domínios (não escala).

---

### 2026-07-24 — GitHub repo público

- **Decidido por:** MaYa
- **Context:** Decisão sobre visibilidade do repo.
- **Decision:** Repo público para servir de referência/blueprint da comunidade MCP.
- **Alternativas consideradas:** Private (mais seguro mas não ajuda a comunidade).

---

### 2026-07-24 — MIT License

- **Decidido por:** MaYa
- **Context:** Escolha de licença open-source.
- **Decision:** MIT License — permissiva, amplamente adotada, zero fricção.
- **Alternativas consideradas:** Apache 2.0 (patent clause complexa), GPL (copyleft restritivo).

---

> Adicione novas decisões no topo desta lista. Não delete entradas — use strikethrough se uma decisão foi revertida.
