# FAQ

## O que é o PLX MCP Server?

Um servidor [MCP](https://modelcontextprotocol.io/) que expõe as ferramentas do ecossistema PLX (Spy, Genius, Type, etc) para qualquer cliente MCP compatível.

## Preciso de uma PLX API key?

Sim. A maioria das tools requer autenticação na API PLX. Veja `.env.example`.

## Quais clientes funcionam?

Qualquer cliente MCP: Claude Desktop, Claude Code, Cursor, Continue, PLX Agent. Veja [compatibility-matrix.md](../contract/compatibility-matrix.md).

## Como adiciono uma nova tool?

1. Adicione no `mcp.json`
2. Documente em [tools-reference.md](../contract/tools-reference.md)
3. Escreva o JSON Schema em `docs/contract/json-schemas/`
4. Siga o [tool-desc-style-guide.md](../contract/tool-desc-style-guide.md)
5. Se for breaking change, veja [versioning-policy.md](../lifecycle/versioning-policy.md)

## Uma tool quebrou. E agora?

1. Verifique o [error-catalog.md](../contract/error-catalog.md)
2. Verifique a versão do servidor (`mcp.json` → `version`)
3. Veja [troubleshooting.md](../integration/troubleshooting.md)
4. Se for bug, abra uma [issue](https://github.com/marceloyago/plx-mcp-server/issues)

## Como reporto vulnerabilidade de segurança?

**NÃO abra issue pública.** Veja [SECURITY.md](../../SECURITY.md).
