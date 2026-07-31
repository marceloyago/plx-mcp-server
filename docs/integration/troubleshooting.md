# Troubleshooting

> Problemas comuns e soluções.

## Tools não aparecem no cliente

**Causa provável:** servidor não inicia ou caminho errado.

**Diagnóstico:**

```bash
# Testar servidor manualmente
echo '{"jsonrpc":"2.0","method":"initialize","params":{"protocolVersion":"2025-03-26"},"id":1}' \
  | node /path/to/plx-mcp-server/dist/index.js
```

Se não responder, há um erro de startup.

**Soluções:**
- Verificar caminho absoluto do `index.js`
- Verificar Node instalado: `node --version`
- Verificar `.env` com `PLX_API_KEY`
- Rodar com `LOG_LEVEL=debug`

## Tool retorna PLX_100 (não autenticado)

**Causa:** API key ausente ou inválida.

**Solução:**
- Verificar `.env`: `PLX_API_KEY` preenchida
- Verificar validade da key na PLX
- Verificar `MCP_AUTH_MODE` (deve ser `api-key` ou `oauth2` em produção)

## Tool retorna PLX_103 (rate limit)

**Causa:** muitas chamadas por minuto.

**Solução:**
- Aumentar `RATE_LIMIT_RPM` no `.env`
- Implementar backoff no cliente
- Verificar se não há loop de tool calls

## Tool retorna PLX_200 (não encontrado)

**Causa:** ID ou URL inválido.

**Solução:**
- Verificar que o produto existe
- Usar `search_products` antes de `get_checkout`

## Tool retorna PLX_202/203 (PLX API indisponível)

**Causa:** PLX API fora ou lenta.

**Solução:**
- Aguardar e tentar novamente (erro `retryable: true`)
- Verificar status.plx.dev

## Latência alta

**Diagnóstico:**

```bash
# Ver logs de latência
journalctl -u plx-mcp-server | grep "duration_ms" | tail -20
```

**Causas comuns:**
- PLX API lenta (externo)
- Output muito grande (> 10KB é truncado)
- Schema validation em payload grande

## Crash do servidor

**Diagnóstico:**

```bash
# Últimos logs antes do crash
journalctl -u plx-mcp-server --since "10 min ago" | tail -50

# Ver OOM
dmesg | grep -i "oom\|killed"
```

**Solução:**
- Se OOM: aumentar limite de memória
- Se crash de código: ver stack trace, abrir issue
- Restart: `systemctl restart plx-mcp-server`

## Logs não aparecem

**Verificar:**
- `LOG_LEVEL` não é `error` (muda pra `info` ou `debug`)
- `LOG_FORMAT=json` (parseable)
- Redirect de stderr não capturado

## Mais Ajuda

- [FAQ](../overview/03-faq.md)
- [Error Catalog](../contract/error-catalog.md)
- [GitHub Issues](https://github.com/marceloyago/plx-mcp-server/issues)
