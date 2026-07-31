# PLX MCP Server

> Model Context Protocol server for the PLX ecosystem.

Servidor [MCP](https://modelcontextprotocol.io/) que expõe as ferramentas, recursos e prompts do ecossistema PLX para qualquer cliente compatível (Claude Desktop, Claude Code, Cursor, PLX Agent, etc).

## Status

| Camada | Estado |
|--------|--------|
| Contract (tools/resources/prompts) | Em desenvolvimento |
| Transport (stdio / SSE / streamable HTTP) | Em desenvolvimento |
| Security (auth, prompt-injection defense) | Em desenvolvimento |
| Stability tier | `experimental` → `beta` → `stable` |

## Quickstart

```bash
# Clone
git clone https://github.com/marceloyago/plx-mcp-server.git
cd plx-mcp-server

# Configure
cp .env.example .env
# Edite .env com suas credenciais

# Instale dependências
# (instruções conforme runtime escolhido)

# Configure no seu cliente MCP
# Veja docs/integration/ para Claude Desktop, Claude Code, PLX Agent
```

## Documentação

A documentação completa está em [`docs/`](docs/). Caminho de leitura recomendado:

1. **[docs/overview/](docs/overview/)** — Visão, quickstart e linguagem ubíqua
2. **[docs/contract/](docs/contract/)** — O que o modelo lê em runtime (manifest, tools, schemas)
3. **[docs/architecture/](docs/architecture/)** — Decisões arquiteturais (C4, ADRs)
4. **[docs/security/](docs/security/)** — Threat model, auth e prompt-injection defense
5. **[docs/lifecycle/](docs/lifecycle/)** — Versionamento e migração (antes do 2º consumidor)

## Estrutura

```
plx-mcp-server/
├── docs/
│   ├── contract/       # O que o modelo lê em runtime
│   ├── overview/       # Porta de entrada para humanos
│   ├── architecture/   # O porquê por trás do como (C4, ADRs)
│   ├── security/       # Auth, threat model, prompt-injection
│   ├── lifecycle/      # Versionamento, deprecation, migração
│   ├── integration/    # Quickstart por cliente (Claude, PLX Agent)
│   ├── quality/        # Testing, eval-harness, benchmarks
│   ├── governance/     # Onboarding, decision-log, telemetry
│   └── operations/     # Deployment, SLOs, runbooks
├── README.md           # Você está aqui
├── mcp.json            # Manifest do servidor MCP
├── CHANGELOG.md
├── LICENSE
├── SECURITY.md
└── CONTRIBUTING.md
```

## Contribuindo

Veja [CONTRIBUTING.md](CONTRIBUTING.md) e [docs/governance/onboarding.md](docs/governance/onboarding.md).

## Licença

Veja [LICENSE](LICENSE).

## Links

- [MCP Specification](https://modelcontextprotocol.io/)
- [Documentation Suite](docs/) — árvore completa
- [Changelog](CHANGELOG.md)
