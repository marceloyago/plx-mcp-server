# Deprecation Policy

> Como removemos tools, resources e prompts sem quebrar consumidores.

## Processo de Deprecação

### 1. Marcar como Deprecated (MINOR release)

- Adicionar `"deprecated": true` na tool/resource/prompt
- Adicionar `"deprecation_message": "Use X no lugar. Será removido em v2.0"`
- Documentar no [CHANGELOG.md](../../CHANGELOG.md)
- Marcar na [tools-reference.md](../contract/tools-reference.md)

### 2. Período de Aviso

- Mínimo **2 releases MINOR** com a tool deprecated antes da remoção
- Mínimo **90 dias** entre deprecation e remoção

### 3. Remoção (MAJOR release)

- Remover a tool do manifest
- Documentar no migration guide
- Atualizar CHANGELOG

## Exemplo

```json
{
  "name": "old_tool",
  "description": "DEPRECATED — Use new_tool no lugar.",
  "deprecated": true,
  "deprecation_message": "Será removido em v2.0. Migre para new_tool.",
  "stability": "deprecated"
}
```

## Comunicação

1. CHANGELOG.md
2. Release notes
3. Log do servidor (warning ao chamar tool deprecated)
4. Migration guide
