# SBOM (Software Bill of Materials)

> Inventário completo de dependências do servidor.

## O que é SBOM

Um SBOM lista todos os componentes de software que compõem o PLX MCP Server — dependências diretas, transitivas, versões, licenças e origem.

## Por que importa

- **Segurança:** quando uma CVE é anunciada, sabemos instantaneamente se somos afetados
- **Compliance:** enterprise exige SBOM antes de adotar
- **Licenças:** garantia de que nenhuma dependência copyleft contamina o MIT

## Formato

O SBOM é gerado em formato [SPDX 2.3](https://spdx.dev/) ou [CycloneDX](https://cyclonedx.org/).

## Geração

```bash
# Gerar SBOM (CycloneDX)
bun run sbom

# Output: sbom.cdx.json
```

Ferramentas suportadas:
- `@cyclonedx/cyclonedx-npm` (Node/Bun)
- `syft` (container)
- `trivy` (container + filesystem)

## Exemplo (resumido)

```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.5",
  "components": [
    {
      "type": "library",
      "name": "@modelcontextprotocol/sdk",
      "version": "1.0.0",
      "purl": "pkg:npm/%40modelcontextprotocol/sdk@1.0.0",
      "licenses": [{"license": {"id": "MIT"}}]
    }
  ]
}
```

## Publicação

O SBOM é:
1. Gerado a cada release
2. Anexado ao GitHub Release
3. Disponibilizado em `https://plx.dev/sbom/mcp-server/x.y.z.json`

## Monitoramento de CVEs

```bash
# Verificar vulnerabilidades conhecidas
bun audit
# ou
trivy sbom sbom.cdx.json
```

Integrado ao CI — PR que introduz CVE crítica bloqueia merge.
