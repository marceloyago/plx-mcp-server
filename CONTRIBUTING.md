# Contribuindo para o PLX MCP Server

Obrigado pelo interesse! Este documento cobre o processo de contribuição.

## Começando

1. Leia [docs/overview/01-quickstart.md](docs/overview/01-quickstart.md)
2. Leia [docs/contract/tools-reference.md](docs/contract/tools-reference.md) — entenda o contrato antes de mudar tools
3. Leia [docs/architecture/adr/](docs/architecture/adr/) — entenda as decisões antes de propôr mudanças

## Como Contribuir

### Reportando Bugs

Abra uma issue com:
- Comportamento esperado vs. atual
- Passos de reprodução
- Versão do servidor MCP e do cliente
- Logs relevantes

### Sugerindo Features

Antes de implementar, abra uma issue de discussão. Mudanças no contract
(tools, resources, prompts) são **breaking changes** quando há mais de um
consumidor — veja [docs/lifecycle/versioning-policy.md](docs/lifecycle/versioning-policy.md).

### Pull Requests

1. Fork + branch: `feat/nome-da-feature` ou `fix/descricao-do-bug`
2. Mantenha o PR focado — um assunto por PR
3. Atualize a documentação correspondente
4. Se mudou o contract, atualize [CHANGELOG.md](CHANGELOG.md) e versão
5. Adicione testes quando aplicável

### Estilo de Código

- Siga o estilo existente do projeto
- Nomes de tools: `verb_noun` (ex: `search_products`, `get_checkout`)
- Descrições de tools seguem [docs/contract/tool-desc-style-guide.md](docs/contract/tool-desc-style-guide.md)

## Code of Conduct

Veja [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Licença

Ao contribuir, você concorda que sua contribuição será licenciada sob a [MIT License](LICENSE).
