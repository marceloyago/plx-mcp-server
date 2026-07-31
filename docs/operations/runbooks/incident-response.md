# Runbook: Incident Response

> O que fazer quando o PLX MCP Server está fora.

## Severity Levels

| Sev | Descrição | Resposta |
|-----|-----------|---------|
| **SEV-1** | Servidor fora, todos os usuários afetados | Imediata, qualquer hora |
| **SEV-2** | Degradado, alguns usuários afetados | < 4h |
| **SEV-3** | Bug não-crítico, workaround existe | < 24h |

## Checklist SEV-1

### 1. Detectar (automático)

Alerta chega via Alertmanager → Slack/Telegram.

### 2. Confirmar (1 min)

```bash
# Health check
curl -f http://plx-mcp-server:37778/health

# Ver processos
ps aux | grep plx-mcp

# Ver logs últimos 5 min
journalctl -u plx-mcp-server --since "5 min ago" --no-pager | tail -50
```

### 3. Conter (5 min)

```bash
# Restart imediato
systemctl restart plx-mcp-server

# Se não voltar, rollback
bash /opt/plx/bin/plx-rollback.sh
```

### 4. Comunicar

- Postar no canal #plx-status: "SEV-1 detectado, investigando"
- Atualizar a cada 15 min

### 5. Resolver

- Identificar causa raiz
- Aplicar fix
- Confirmar health check
- Postar resolução

### 6. Postmortem

Dentro de 48h, preencher [TEMPLATE.md](../postmortems/TEMPLATE.md).

## Comandos de Emergência

```bash
# Restart rápido
systemctl restart plx-mcp-server

# Rollback para última versão estável
/opt/plx/bin/plx-rollback.sh

# Desligar safe mode (auth=none, log=debug)
plx-mcp-server --safe-mode

# Dump de estado para debug
plx-mcp-server --dump-state > /tmp/plx-dump.json
```

## Contatos

| Função | Contato |
|--------|---------|
| On-call | MaYa (DM) |
| PLX API | #plx-api |
| Infra | #plx-infra |
