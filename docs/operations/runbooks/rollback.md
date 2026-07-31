# Runbook: Rollback

> Como reverter para uma versão anterior do servidor.

## Quando Fazer Rollback

- SEV-1 após deploy
- Regression detectada
- Erros > 5% pós-deploy

## Procedimento

### Rollback Rápido (systemd)

```bash
# 1. Ver versões disponíveis
ls -la /opt/plx/dist/versions/

# 2. Parar servidor
systemctl stop plx-mcp-server

# 3. Symlink para versão anterior
ln -sfn /opt/plx/dist/versions/0.1.4/ /opt/plx/dist/current

# 4. Reiniciar
systemctl start plx-mcp-server

# 5. Health check
curl -f http://localhost:37778/health
```

### Rollback via Script

```bash
/opt/plx/bin/plx-rollback.sh [--version 0.1.4]
```

O script:
1. Lista versões disponíveis
2. Pergunta qual versão (ou usa a anterior automaticamente)
3. Para o serviço
4. Troca o symlink
5. Inicia o serviço
6. Faz health check
7. Confirma rollback no log

### Rollback do Contract (manifest)

Se a regressão for no contract (tool quebrou):

```bash
# Reverter mcp.json para versão anterior
git log --oneline mcp.json
git checkout <commit-anterior> -- mcp.json
systemctl restart plx-mcp-server
```

## Pós-Rollback

1. Confirmar versão: `curl http://localhost:37778/version`
2. Confirmar tools: `curl http://localhost:37778/tools/list | jq length`
3. Monitorar error rate por 15 min
4. Se estável, abrir issue para investigar a regressão
5. Postmortem se foi SEV-1
