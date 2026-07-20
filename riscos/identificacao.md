# Etapa 1 — Identificação de Riscos

**Projeto:** Sistema de Agendamento de Consultas Médicas
**Cenário:** Plataforma para marcação/cancelamento de consultas, integração com agenda de profissionais de saúde, envio de lembretes automáticos e armazenamento de dados clínicos básicos (histórico de consultas, convênio, etc.).

## Riscos identificados

| # | Categoria | Descrição do risco |
|---|-----------|---------------------|
| R1 | Segurança/Privacidade | Vazamento ou acesso indevido a dados sensíveis de saúde dos pacientes |
| R2 | Segurança | Ataques de engenharia social ou phishing visando credenciais de profissionais de saúde |
| R3 | Disponibilidade | Indisponibilidade do sistema em horários de pico (manhãs, véspera de feriados) |
| R4 | Integração | Falhas na integração com sistemas de convênios/planos de saúde |
| R5 | Integração | Conflitos de horário (double booking) por falha de sincronização com agendas dos médicos |
| R6 | Adoção/Usuário | Resistência de pacientes com menor familiaridade digital (ex.: público idoso) |
| R7 | Adoção/Usuário | Resistência de profissionais de saúde acostumados a processos manuais/telefônicos |
| R8 | Escopo | Aumento de escopo (scope creep) por novas solicitações durante o desenvolvimento |
| R9 | Regulatório | Não conformidade com a LGPD e normas do CFM sobre prontuário eletrônico |
| R10 | Operacional | Ausência de plano de contingência para falhas no envio de lembretes (SMS/e-mail), gerando faltas de pacientes |