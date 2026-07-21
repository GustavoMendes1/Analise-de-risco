# Etapa 4 — Comunicação de Status para Stakeholders

**Projeto:** Sistema de Agendamento de Consultas Médicas

## Comunicação de Status

**Assunto:** Status dos Riscos do Projeto — Sistema de Agendamento de Consultas

Prezados(as),

Segue abaixo o resumo de status do projeto, com destaque para os riscos mapeados, as ações em andamento e os pontos que dependem de decisão da diretoria.

---

### Sumário Executivo

O desenvolvimento do sistema de agendamento de consultas médicas segue em curso, com entregas parciais já validadas nas funcionalidades de cadastro de pacientes e marcação de consultas. Cinco riscos foram mapeados ao longo do projeto, sendo dois deles classificados como críticos: segurança dos dados de saúde e phishing direcionado a profissionais da área. Ações de mitigação já estão em andamento para os itens de maior prioridade, e há três pontos que necessitam de decisão ou apoio da diretoria para que o cronograma seja mantido.

### Situação Atual do Projeto

O projeto está na fase intermediária de desenvolvimento, com os módulos de cadastro e marcação/cancelamento de consultas concluídos e em fase de testes. Os módulos de integração com convênios e de envio automático de lembretes estão em desenvolvimento e devem ser finalizados nas próximas duas sprints. Não há, até o momento, impacto confirmado no prazo final de entrega, mas dois pontos de atenção (integração com convênios e cobertura de testes) exigem monitoramento próximo para evitar atrasos.

### Riscos Identificados

| Risco | Nível | Situação |
|---|:---:|---|
| Vazamento/acesso indevido a dados de saúde | Crítico | Em mitigação |
| Phishing/engenharia social contra profissionais | Crítico | Em mitigação |
| Indisponibilidade em horários de pico | Alto | Ação planejada |
| Falha na integração com convênios | Alto | Em mitigação |
| Conflitos de horário (double booking) | Alto | Em mitigação |
| Não conformidade com LGPD/CFM | Alto | Em avaliação jurídica |
| Aumento de escopo (scope creep) | Alto | Monitorado |
| Resistência de pacientes/profissionais à adoção | Moderado | Ação planejada |
| Falha no envio de lembretes | Moderado | Ação planejada |

### Ações em Andamento

- Implementação de criptografia em trânsito e em repouso para os dados dos pacientes, com controle de acesso baseado em perfil (RBAC);
- Configuração de autenticação multifator (MFA) para o acesso de profissionais de saúde à plataforma;
- Validação da integração com os sistemas de convênios em ambiente de homologação, antes da liberação em produção;
- Implementação de mecanismo de bloqueio de horário (lock) para evitar conflitos de agendamento entre pacientes.

### O que Precisa Ser Decidido

- **Validação jurídica da conformidade com a LGPD**: é necessário o envolvimento da área jurídica para revisar o tratamento de dados de saúde antes do lançamento em produção;
- **Priorização de testes**: a equipe recomenda reservar tempo adicional na sprint final exclusivamente para testes de regressão nos fluxos críticos (agendamento, cancelamento e cobrança por falta); pedimos aval da diretoria para essa alocação;
- **Plano de comunicação com pacientes e clínicas**: definir, junto à diretoria, como será conduzida a divulgação da nova plataforma e o suporte alternativo (telefone/WhatsApp) durante o período de transição.

Seguimos monitorando os riscos de forma contínua e traremos atualizações a cada marco relevante do projeto.

Atenciosamente,
**Equipe de Gestão do Projeto**