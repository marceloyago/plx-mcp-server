# Capacity Planning

> Estimativas de recursos necessários conforme a base de usuários cresce.

## Regra Geral

1 conexão MCP ativa ≈ 50MB RAM + 1 thread.

## Estimativas

| Usuários Concorrentes | CPU | RAM | Rede | Notas |
|----------------------|-----|-----|------|-------|
| 1-10 | 1 core | 512MB | 10 Mbps | VPS mínimo, stdio local |
| 10-50 | 2 cores | 2GB | 50 Mbps | VPS pequeno |
| 50-200 | 4 cores | 4GB | 200 Mbps | VPS médio + proxy |
| 200-1000 | 8 cores | 16GB | 1 Gbps | Cluster/load balancer |
| 1000+ | Horizontal scale | Horizontal scale | Multi-region | K8s + autoscaler |

## Gargalos Conhecidos

1. **PLX API latency** — cada tool call espera a API PLX responder. Gargalo externo.
2. **JSON Schema validation** — CPU-bound em payloads grandes. Mitigado com schema compilation cacheada.
3. **Output sanitization** — CPU-bound em outputs grandes. Mitigado com limite de 10KB.
4. **Conexões simultâneas** — cada conexão mantém estado. Mitigado com timeout de sessão.

## Auto-scaling

Para deploy em K8s:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: plx-mcp-server
spec:
  minReplicas: 2
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

## Monitoramento de Capacidade

Dashboard `plx-mcp-capacity` monitora:
- Conexões ativas vs. limite
- CPU/RAM utilizados
- Latência de PLX API
- Queue depth (tools aguardando resposta)
