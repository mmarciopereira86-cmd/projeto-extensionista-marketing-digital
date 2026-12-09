# 03 — Fluxo de consulta e acompanhamento

## Objetivo

Representar o processo de agendamento, confirmação, reagendamento, falta, realização da consulta e acompanhamento posterior, conforme as demonstrações registradas nos treinamentos.

O desenho evidencia as etapas em que a equipe precisa atualizar o CRM para que as automações possam atuar.

## Diagrama

```mermaid
flowchart TD
    INICIO["Contato qualificado pela equipe"]
    INICIO --> CADASTRO["Equipe registra consulta, data, horário, profissional e WhatsApp"]
    CADASTRO --> STATUS["Equipe define status: Agendado"]
    STATUS --> DADOS{"Campos necessários estão preenchidos?"}

    DADOS -->|"Não"| CORRIGIR["Equipe completa ou corrige os dados"]
    CORRIGIR --> DADOS
    DADOS -->|"Sim"| ESPERA["Workflow aguarda até um dia antes"]
    ESPERA --> LEMBRETE["Envia lembrete automático pelo WhatsApp"]

    LEMBRETE --> RESPOSTA{"Como o paciente responde?"}
    RESPOSTA -->|"Clica em Confirmar consulta"| CONFIRMADO["Status atualizado automaticamente para Confirmado"]
    RESPOSTA -->|"Responde por texto ou outro canal"| MANUALCONF["Equipe confere a conversa e atualiza o status manualmente"]
    
    LEMBRETE --> REAG["Solicita reagendamento"]
    REAG --> CONVERSA["Equipe conversa e combina nova data"]
    CONVERSA --> ATUALIZA["Equipe atualiza data, horário e status para Reagendado"]
    ATUALIZA --> MSGREAG["Mensagem de reagendamento demonstrada como automática"]

    LEMBRETE --> CANCELA["Se houver cancelamento, equipe registra status Cancelado"]
    LEMBRETE --> FALTA["Se houver ausência, equipe confirma após o período de tolerância"]
    FALTA --> STATUSFALTA["Equipe atualiza status para Faltou"]
    STATUSFALTA --> MSGFALTA["Workflow envia mensagem perguntando sobre reagendamento"]

    CONFIRMADO --> REALIZADO{"Procedimento foi realizado?"}
    MANUALCONF --> REALIZADO
    MSGREAG --> REALIZADO

    REALIZADO -->|"Sim"| FECHAR["Equipe conclui o negócio de procedimento"]
    FECHAR --> REALIZADOCRM["Status da consulta atualizado para Realizado"]
    REALIZADOCRM --> PESQUISA["Após cerca de uma hora, workflow envia pesquisa de satisfação"]
    REALIZADOCRM --> POS["Mensagem de pós-consulta demonstrada"]
    REALIZADO -->|"Não ou ainda não"| PENDENTE["Equipe mantém ou atualiza o registro conforme a ocorrência"]
```

## Regras e responsabilidades documentadas

| Etapa | Ação automática demonstrada | Ação manual da equipe |
|---|---|---|
| Agendamento | Lembrete pelo WhatsApp um dia antes, quando as condições são atendidas | Registrar data, horário, profissional, WhatsApp e status Agendado |
| Confirmação pelo botão | Atualiza status para Confirmado | Conferir respostas recebidas por texto ou outros canais |
| Reagendamento | Mensagem imediata após a alteração do status, conforme fluxo apresentado | Negociar nova data e atualizar data, horário e status |
| Cancelamento | Não há ação automática específica comprovada para todos os casos | Registrar o cancelamento |
| Falta | Envia mensagem após o status ser alterado para Faltou | Confirmar a ausência após o período de tolerância e atualizar o status |
| Consulta realizada | Atualiza status para Realizado após fechamento do negócio de procedimento, conforme fluxo apresentado | Concluir corretamente o negócio |
| Pesquisa de satisfação | Envio demonstrado após aproximadamente uma hora | Atualizar o procedimento no momento correto e conferir o envio |
| Pós-consulta | Mensagem posterior demonstrada | Manter a data de realização corretamente registrada |

## Cuidados e limitações

1. O lembrete de consulta dependia de status Agendado, data, horário, profissional e número de WhatsApp preenchidos.
2. A confirmação por clique no botão era apresentada como automática. Uma resposta livre por texto exigia conferência e atualização pela equipe.
3. O clique em reagendamento não definia sozinho uma nova data. A equipe precisava negociar e registrar o novo horário antes de alterar o status.
4. A falta não era marcada automaticamente apenas porque o horário havia passado. A equipe precisava confirmar a ausência e alterar o status.
5. O fechamento do negócio de procedimento foi apresentado como condição para atualizar a consulta para Realizado. O critério técnico exato deve ser conferido na configuração atual.
6. O prazo da mensagem de pós-consulta apareceu como um dia em um registro de maio e dois dias em julho. O prazo atualmente configurado precisa ser confirmado.
7. Em 09/10/2026 foi identificado um problema no link de avaliação em dispositivos móveis. A correção deve ser testada antes de afirmar que o link está funcionando.
8. Os fluxos representam comportamentos demonstrados em reuniões de 2026 e não constituem uma exportação dos workflows ativos na data atual.

## Fontes internas

- `solucoes/sales-hub-starter/automacoes.md`
- `solucoes/marketing-hub-pro/automacoes.md`
- `documentacao/14-validacao-e-resultados.md`
- Reuniões de 25/05/2026, 28/07/2026, 05/08/2026, 12/08/2026 e 09/10/2026
