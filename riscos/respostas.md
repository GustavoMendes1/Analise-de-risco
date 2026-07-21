# Etapa 3 — Definição de Estratégias de Resposta

**Projeto:** Sistema de Agendamento de Consultas Médicas

## Estratégias de resposta por risco

| # | Risco | Nível | Estratégia | Ações principais |
|---|-------|:---:|---|---|
| R1 | Vazamento/acesso indevido a dados de saúde | Crítico | **Mitigar** | Criptografia em trânsito e repouso; controle de acesso por papéis (RBAC); auditoria de logs de acesso a prontuários; testes de penetração periódicos |
| R2 | Phishing contra profissionais | Crítico | **Mitigar** | Autenticação multifator (MFA); treinamento de conscientização de segurança; monitoramento de tentativas de acesso suspeitas |
| R3 | Indisponibilidade em horários de pico | Alto | **Mitigar** | Arquitetura escalável (auto scaling); testes de carga; monitoramento com alertas proativos |
| R4 | Falha na integração com convênios | Alto | **Mitigar** | Ambiente de homologação com parceiros; contratos de SLA; circuit breaker para falhas de API externa |
| R5 | Conflitos de horário (double booking) | Alto | **Mitigar** | Mecanismo de lock/transação atômica na confirmação de agendamento; sincronização em tempo real |
| R6 | Resistência de pacientes | Moderado | **Mitigar** | Interface simplificada e acessível; suporte por telefone/WhatsApp como alternativa ao autoatendimento |
| R7 | Resistência de profissionais de saúde | Moderado | **Mitigar** | Treinamento e onboarding; envolvimento de "usuários-chave" desde o início do projeto |
| R8 | Aumento de escopo | Alto | **Mitigar** | Processo formal de controle de mudanças (change request); backlog priorizado com critérios claros |
| R9 | Não conformidade com LGPD/CFM | Alto | **Evitar** | Consultoria jurídica desde o início; DPO envolvido no design do sistema (privacy by design) |
| R10 | Falha no envio de lembretes | Moderado | **Mitigar** | Múltiplos canais de notificação (SMS + e-mail + push); reenvio automático em caso de falha |

## Estratégia priorizada (destaque)

A estratégia considerada **mais importante para o projeto** é a de **mitigação do risco R1 — segurança e privacidade dos dados de saúde**, por meio de:

1. Criptografia de dados em trânsito (TLS) e em repouso (AES-256);
2. Controle de acesso baseado em papéis (RBAC), restringindo quem visualiza dados clínicos;
3. Auditoria e log de todos os acessos a prontuários, com trilha de auditoria imutável;
4. Testes de segurança (pentest) periódicos antes de cada release relevante.

Justificativa: por se tratar de **dados sensíveis de saúde**, uma falha aqui tem impacto legal (LGPD/ANPD), financeiro (multas) e reputacional (perda de confiança de pacientes e clínicas) muito superior a qualquer outro risco do projeto, tornando essa a resposta de maior prioridade estratégica.