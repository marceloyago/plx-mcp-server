# Disaster Recovery

> Como recuperar de falhas maiores.

## Cenários

### 1. Servidor Fora (crash/OOM)

**Sintoma:** Processo morre, clientes perdem conexão.

**Recuperação:**
- stdio: Cliente reinicia automaticamente o processo
- HTTP: Load balancer roteia para réplica saudável
- Se sem réplica: restart via systemd/pm2

```bash
# systemd
systemctl restart plx-mcp-server

# pm2
pm2 restart plx-mcp-server
```

**RTO:** < 1min (auto-restart) | **RPO:** 0 (stateless)

### 2. PLX API Indisponível

**Sintoma:** Tools retornam `PLX_202` ou `PLX_203`.

**Recuperação:**
- Tools retornam erro `retryable: true`
- Cliente aplica backoff exponencial
- Cache de último-response válido por 5 min (stale-while-revalidate)
- Status page: status.plx.dev

**RTO:** Depende da PLX | **RPO:** N/A

### 3. Corrupção de Config

**Sintoma:** Servidor não inicia, erro de config.

**Recuperação:**
```bash
# Restaurar .env do backup
cp /backups/plx-mcp/.env.latest .env

# Ou regenerar do .env.example
cp .env.example .env
# Preencher credenciais
```

**RTO:** < 5min | **RPO:** Config está em git

### 4. Perda de Host

**Sintoma:** VPS/servidor perdido.

**Recuperação:**
1. Provisionar novo host
2. `git clone` + `cp .env.example .env`
3. Restaurar `.env` do vault (1Password / bitwarden)
4. `docker compose up -d`

**RTO:** < 30min | **RPO:** 0 (stateless)

## Backups

O servidor é **stateless** — não há banco de dados próprio. Backups necessários:

| Item | Frequência | Retenção | Local |
|------|-----------|----------|-------|
| `.env` | On-change | 90 dias | 1Password + git-encrypted |
| `mcp.json` | On-change | Perpétuo | Git |
| Logs | Contínuo | 30 dias | Loki/S3 |

## Teste de DR

Executar quarterly:
1. Desligar servidor em staging
2. Restaurar do zero em host novo
3. Medir RTO
4. Validar todas as tools funcionam
