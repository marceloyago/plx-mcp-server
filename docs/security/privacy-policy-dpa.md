# Privacy Policy & DPA

> Política de privacidade e Data Processing Agreement.

## Resumo Executivo

O PLX MCP Server é **stateless**. Não armazena dados de usuários. Funciona como camada de transporte entre o cliente MCP e a API PLX.

## Dados Processados

| Dado | Origem | Processamento | Retenção |
|------|--------|---------------|----------|
| Tool inputs | Cliente MCP | Validados e repassados à PLX API | 0 (não persistido) |
| Tool outputs | PLX API | Sanitizados e retornados ao cliente | 0 (não persistido) |
| Auth tokens | PLX OAuth | Validados em memória | Cache de sessão apenas |
| Logs | Servidor | Estruturados, sem PII | 30 dias |
| Telemetria | Servidor | Anônima, opt-in | 30 dias |

## Compartilhamento

Nenhum dado é compartilhado com terceiros. O servidor fala apenas com:
- Cliente MCP (origem da conexão)
- PLX API (backend autorizado)

## Direitos do Titular (LGPD/GDPR)

| Direito | Como exercer |
|---------|-------------|
| Acesso | Solicitar à PLX (data controller) |
| Correção | Solicitar à PLX |
| Deleção | Revogar OAuth token; servidor é stateless |
| Portabilidade | Solicitar à PLX |
| Oposição | Revogar consentimento (desconectar) |

## DPA (Data Processing Agreement)

**Controller:** PLX (detém a relação com o usuário)
**Processor:** PLX MCP Server (processa dados em nome do controller)

Obrigações do Processor:
1. Processar dados somente sob instrução do Controller
2. Garantir confidencialidade
3. Implementar medidas técnicas (TLS, auth, sanitização)
4. Notificar Controller de brechas em até 72h
5. Auxiliar em auditorias LGPD/GDPR

## Brechas

Em caso de brecha de segurança:
1. Notificar Controller (PLX) em até 72h
2. Documentar incidente (postmortem)
3. Notificar autoridades se aplicável
4. Notificar titulares se risco alto

Contato: privacy@plx.dev
