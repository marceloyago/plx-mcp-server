# Versioning Policy

> Como o PLX MCP Server versiona seu contract.

## SemVer

Seguimos [Versionamento Semântico](https://semver.org/): `MAJOR.MINOR.PATCH`

### MAJOR — Breaking Change

Qualquer mudança que quebra compatibilidade com consumidores existentes:
- Remover uma tool existente
- Mudar o nome de uma tool
- Mudar o `inputSchema` de forma incompatível (campo obrigatório novo, tipo mudado)
- Mudar o formato do output

**Com >1 consumidor, mudança de schema é breaking change contratual.** Antes de remover/renomear, siga a [deprecation policy](deprecation-policy.md).

### MINOR — Adição

Adição compatível com versões anteriores:
- Nova tool adicionada
- Novo resource adicionado
- Novo prompt adicionado
- Campo opcional novo em inputSchema

### PATCH — Correção

- Fix de bug
- Melhoria de descrição
- Mudança de metadata (sem mudar schema)

## Versionamento do Manifest

O `mcp.json` contém `"version": "x.y.z"`. O servidor reporta essa versão no handshake `initialize`.

## Release Notes

Cada release tem notas em [docs/lifecycle/release-notes/](release-notes/).

## Migration Guides

Breaking changes têm migration guides em [docs/lifecycle/migration-guides/](migration-guides/).
