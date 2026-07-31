# Sequence Diagram: Tool Call

> Sequência detalhada de uma chamada de tool.

## tools/call — Happy Path

```
Cliente          Transport       Auth          RateLimit     Schema        Handler       PLX API        Sanitizer     Audit
  │                 │              │              │            │              │             │              │            │
  │ tools/call      │              │              │            │              │             │              │            │
  ├────────────────►│              │              │            │              │             │              │            │
  │                 │ dispatch     │              │            │              │             │              │            │
  │                 ├─────────────►│              │            │              │             │              │            │
  │                 │              │ verify token │            │              │             │              │            │
  │                 │              │   OK         │            │              │             │              │            │
  │                 │              ├─────────────►│            │              │             │              │            │
  │                 │              │              │ check      │              │             │              │            │
  │                 │              │              │  bucket    │              │             │              │            │
  │                 │              │              │   OK       │              │             │              │            │
  │                 │              │              ├───────────►│              │             │              │            │
  │                 │              │              │            │ validate     │             │              │            │
  │                 │              │              │            │  schema      │             │              │            │
  │                 │              │              │            │   OK         │             │              │            │
  │                 │              │              │            ├─────────────►│             │              │            │
  │                 │              │              │            │              │ handler()   │              │            │
  │                 │              │              │            │              ├────────────►│              │            │
  │                 │              │              │            │              │             │ fetch data   │            │
  │                 │              │              │            │              │◄────────────┤              │            │
  │                 │              │              │            │              │ raw output  │              │            │
  │                 │              │              │            │              ├───────────────────────────►│            │
  │                 │              │              │            │              │             │              │ sanitize   │
  │                 │              │              │            │              │             │              ├───────────►│
  │                 │              │              │            │              │             │              │            │ log
  │                 │              │              │            │              │             │              │            │
  │                 │              │              │            │              │◄───────────────────────────┤            │
  │                 │              │              │            │ result       │             │              │            │
  │                 │              │              │            ├◄─────────────┤             │              │            │
  │ result          │              │              │            │              │             │              │            │
  │◄────────────────┤              │              │            │              │             │              │            │
```

## tools/call — Error Path (Auth Failure)

```
Cliente    Transport    Auth
  │           │           │
  │ tools/call│           │
  ├──────────►│           │
  │           │ dispatch  │
  │           ├──────────►│
  │           │           │ verify → FAIL
  │           │           │ PLX_100
  │           │◄──────────┤
  │ error     │           │
  │ PLX_100   │           │
  │◄──────────┤           │
```

## Timeout

Se a PLX API demora mais que o timeout configurado (default 30s):

```
Handler → PLX API (timeout 30s) → PLX_203 (retryable)
```

O cliente recebe `PLX_203` com `retryable: true` e aplica backoff.
