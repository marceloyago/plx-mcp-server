# Data Governance & PII

> Como lidamos com dados pessoais identificáveis (PII).

## O que é PII no contexto PLX

| Tipo | Exemplo | Coletado? |
|------|---------|-----------|
| Nome | "João Silva" | Não diretamente (PLX API detém) |
| Email | user@email.com | Não diretamente |
| CPF | 123.456.789-00 | Nunca |
| Dados de compra | histórico, valor | Via PLX API (transient) |
| IP do cliente | 192.168.1.1 | Sim (logs) |

## Princípios

### 1. Minimização

O servidor MCP coleta o mínimo necessário. Se uma tool não precisa de PII, ela não recebe.

### 2. Transitoriedade

PII que passa pelas tools é **transitória** — não é persistida em logs, cache ou telemetria.

### 3. Mascaramento

Se PII aparece em logs (erro, debug), é mascarada:

```
Original:  user@example.com
Logado:    us***@exa***.com
```

### 4. Direito ao Esquecimento

Usuário pode solicitar deleção de dados. Como o servidor é stateless, não há dados para deletar — o usuário revoga o OAuth token na PLX.

## LGPD/GDPR

| Requisito | Status |
|-----------|--------|
| Base legal | Consentimento (OAuth) |
| Finalidade | Especificada no scope |
| Acesso | Via PLX (data controller) |
| Retenção | 0 no servidor (stateless) |
| DPO | designado@plx.dev |

## Data Flow PII

```
Cliente MCP → PLX MCP Server → PLX API (detém PII)
     │                           │
     │                           └── Retorna dados (com PII)
     │
     └── Output sanitizado (PII mascarada se logada)
```

O servidor é um **pass-through**, não um datastore.
