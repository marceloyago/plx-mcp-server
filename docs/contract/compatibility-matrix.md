# Compatibility Matrix

> Quais clientes MCP funcionam com o PLX MCP Server e em quais transports.

## Legenda

- ✅ Funciona
- ⚠️ Funciona com limitações
- ❌ Não funciona
- 🔜 Planejado

## Transporte stdio

| Cliente | Status | Notas |
|---------|--------|-------|
| Claude Desktop (macOS) | ✅ | Testado, production-ready |
| Claude Desktop (Windows) | ✅ | Testado |
| Claude Code | ✅ | Via `claude mcp add` |
| Cursor | ✅ | Via config MCP |
| Continue | ✅ | Via config MCP |
| PLX Agent (Hermes) | ✅ | Nativo |
| Windsurf | ✅ | Via config MCP |
| VS Code (MCP ext) | ✅ | Via extension |

## Transporte SSE / Streamable HTTP

| Cliente | Status | Notas |
|---------|--------|-------|
| Claude Desktop | 🔜 | SSE planejado v0.2 |
| Claude Code | 🔜 | HTTP planejado v0.2 |
| Cursor | 🔜 | |
| PLX Agent | 🔜 | |
| Web clients | 🔜 | |

## Funcionalidades por Cliente

| Feature | Claude Desktop | Claude Code | Cursor | PLX Agent |
|---------|---------------|-------------|--------|-----------|
| tools/list | ✅ | ✅ | ✅ | ✅ |
| tools/call | ✅ | ✅ | ✅ | ✅ |
| resources/list | ✅ | ✅ | ⚠️ | ✅ |
| resources/read | ✅ | ✅ | ⚠️ | ✅ |
| prompts/list | ✅ | ✅ | ❌ | ✅ |
| prompts/get | ✅ | ✅ | ❌ | ✅ |
| logging | ✅ | ✅ | ⚠️ | ✅ |
| requires_confirmation | ✅ | ✅ | ❌ | ✅ |

## Versões de Protocolo MCP

| Versão | Suportada | Notas |
|--------|-----------|-------|
| 2024-11-05 | ✅ | |
| 2025-03-26 | ✅ | |
| latest | ✅ | |
