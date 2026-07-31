# Testing Strategy

> Testes tradicionais não pegam "o agent usou a tool na hora certa".

## Pirâmide de Testes

```
        ▲
        │   Eval Harness (LLM judge — "a tool certa foi chamada?")
        │
        ├── Integration (MCP client → server → PLX API mock)
        │
        ├── Contract (schema validation de tools/resources/prompts)
        │
        └── Unit (handlers, parsers, validators)
```

## Níveis

### 1. Unit Tests

Cada handler de tool é testado isoladamente com inputs controlados.

- Validar JSON Schema (input válido aceito, inválido rejeitado)
- Validar sanitização de output
- Validar error codes (PLX_001 a PLX_902)
- Mock da PLX API

### 2. Contract Tests

Garantem que o manifest (`mcp.json`) e os schemas tão consistentes.

- Toda tool no manifest tem schema correspondente
- Toda tool tem `description` seguindo o style guide
- Toda tool tem `stability` definida
- Error codes no catálogo cobrem todos os paths de erro

### 3. Integration Tests

Testam o fluxo completo: MCP client → server → PLX API (mock).

- `tools/list` retorna todas as tools do manifest
- `tools/call` com input válido retorna output esperado
- `tools/call` com input inválido retorna erro correto
- `resources/list` e `resources/read` funcionam
- Auth: sem credencial → PLX_100

### 4. Eval Harness

O teste que importa de verdade em MCP: **o modelo chamou a tool certa na hora certa?**

Veja [eval-harness.md](eval-harness.md).
