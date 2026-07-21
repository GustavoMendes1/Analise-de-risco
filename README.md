# Gestão de Riscos — Sistema de Agendamento de Consultas Médicas

Este repositório reúne os artefatos de gestão de riscos desenvolvidos para o projeto de um aplicativo/sistema de agendamento de consultas médicas, cobrindo desde a identificação dos riscos até a comunicação de status para os stakeholders.

## Sobre o projeto

O sistema contempla funcionalidades de marcação e cancelamento de consultas, integração com a agenda de profissionais de saúde e de convênios/planos de saúde, envio de lembretes automáticos aos pacientes e armazenamento de dados clínicos básicos (histórico de consultas, convênio, etc.).

## Estrutura do repositório

```
.
├── Riscos/
│   ├── Etapa1 - Identificação de Riscos.md
│   ├── Etapa 2 - Análise dos Riscos.md
│   └── Etapa 3 - Definição de Estratégias de Resposta.md
└── comunicacao/
    └── Etapa 4 - Comunicação de Status para Stakeholders.md
```

## Conteúdo de cada etapa

**Etapa 1 — Identificação de Riscos**
Levantamento dos principais riscos do projeto, organizados por categoria (segurança, disponibilidade, integração, adoção, escopo, regulatório e operacional).

**Etapa 2 — Análise dos Riscos**
Avaliação de cada risco quanto à probabilidade de ocorrência e ao impacto no projeto, consolidada em uma matriz de priorização (Baixo, Moderado, Alto, Crítico).

**Etapa 3 — Definição de Estratégias de Resposta**
Definição, para cada risco priorizado, de uma estratégia de resposta (Mitigar, Transferir, Aceitar ou Evitar) com as respectivas ações de tratamento.

**Etapa 4 — Comunicação de Status para Stakeholders**
Relatório de status direcionado à diretoria, com sumário executivo, situação atual do projeto, riscos identificados, ações em andamento e pontos que dependem de decisão.

## Principais riscos do projeto

- Vazamento ou acesso indevido a dados sensíveis de saúde dos pacientes
- Falha na integração com sistemas de convênios/planos de saúde
- Conflitos de horário (double booking) por falha de sincronização de agendas
- Não conformidade com a LGPD e normas do CFM
- Resistência de pacientes e profissionais de saúde à adoção da plataforma