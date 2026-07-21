# Etapa 2 — Análise dos Riscos

**Projeto:** Sistema de Agendamento de Consultas Médicas

## Critérios utilizados

- **Probabilidade:** Baixa / Média / Alta
- **Impacto:** Baixo / Médio / Alto
- **Nível de risco (prioridade):** Probabilidade x Impacto → Baixo, Moderado, Alto, Crítico

## Matriz de Análise de Riscos

| # | Risco | Probabilidade | Impacto | Nível de Risco |
|---|-------|:---:|:---:|:---:|
| R1 | Vazamento/acesso indevido a dados de saúde | Média | Alto | **Crítico** |
| R2 | Phishing/engenharia social contra profissionais | Média | Alto | **Crítico** |
| R3 | Indisponibilidade em horários de pico | Média | Médio | Alto |
| R4 | Falha na integração com convênios | Alta | Médio | Alto |
| R5 | Conflitos de horário (double booking) | Alta | Médio | Alto |
| R6 | Resistência de pacientes (baixa familiaridade digital) | Média | Médio | Moderado |
| R7 | Resistência de profissionais de saúde | Média | Médio | Moderado |
| R8 | Aumento de escopo (scope creep) | Alta | Médio | Alto |
| R9 | Não conformidade com LGPD/CFM | Baixa | Alto | Alto |
| R10 | Falha no envio de lembretes | Média | Baixo | Moderado |

## Análise complementar

- Os riscos **R1 e R2** (segurança/privacidade) foram classificados como **críticos**, pois qualquer incidente envolvendo dados de saúde tem consequências legais (LGPD, sanções da ANPD), financeiras (multas) e reputacionais severas — mesmo com probabilidade moderada, o impacto justifica a máxima prioridade.
- Os riscos de integração (**R4, R5**) têm alta probabilidade por dependerem de sistemas de terceiros fora do controle direto da equipe, mas impacto controlável com validações e testes.
- **R8** (scope creep) é comum em projetos com múltiplos stakeholders (clínicas, pacientes, convênios) e tende a se agravar sem um processo formal de controle de mudanças.
- Riscos ligados à adoção de usuários (**R6, R7**) têm impacto mais gerencial que técnico, mas afetam diretamente o sucesso do produto.