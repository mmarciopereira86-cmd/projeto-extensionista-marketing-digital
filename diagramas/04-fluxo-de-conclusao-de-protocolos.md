# 04 — Fluxo de conclusão de protocolos

## Objetivo

Representar o acompanhamento de tratamentos organizados em várias sessões e a condição demonstrada para o envio da mensagem de conclusão.

O diagrama separa a atualização manual dos dados de sessão da condição automática de encerramento.

## Diagrama

```mermaid
flowchart TD
    INICIO["Equipe cria ou atualiza o negócio no pipeline Protocolos"]
    INICIO --> CADASTRO["Equipe registra quantidade de sessões e informações do tratamento"]
    CADASTRO --> ATENDIMENTO["As sessões são realizadas ao longo do tratamento"]
    ATENDIMENTO --> ATUALIZA["Equipe registra sessões realizadas e atualiza a situação do tratamento"]
    ATUALIZA --> CALCULO["HubSpot apresenta o controle de sessões restantes conforme os campos configurados"]
    CALCULO --> CONDICAO{"Status Finalizado e sessões restantes iguais a zero?"}

    CONDICAO -->|"Não"| CONTINUA["Tratamento continua em acompanhamento"]
    CONTINUA --> ATENDIMENTO

    CONDICAO -->|"Sim"| WORKFLOW["Condição do workflow é atendida"]
    WORKFLOW --> MENSAGEM["Mensagem automática de conclusão é enviada"]
    MENSAGEM --> FIM["Registro permanece disponível para consulta no CRM"]
```

## Responsabilidades

**Ações da equipe:**
- selecionar o pipeline Protocolos quando o registro representar um tratamento estruturado em várias sessões;
- registrar corretamente a quantidade de sessões;
- atualizar as sessões realizadas;
- conferir as sessões restantes;
- atualizar a situação para Finalizado somente quando o tratamento tiver sido concluído.

**Ação automática demonstrada:**

O workflow apresentado podia enviar uma mensagem de conclusão quando o tratamento estivesse com status Finalizado e a quantidade de sessões restantes fosse igual a zero.

## Limites da documentação

- O cálculo de sessões restantes depende dos campos preenchidos e da configuração existente.
- O diagrama não representa uma automação de agendamento de todas as sessões.
- O encerramento de um protocolo é diferente do fechamento de um negócio de procedimento e da atualização do status de uma consulta.
- A lógica foi demonstrada em treinamentos de agosto de 2026; a configuração e o histórico de execução atuais devem ser conferidos.

## Fontes internas

- `solucoes/sales-hub-starter/pipelines.md`
- `solucoes/sales-hub-starter/automacoes.md`
- `solucoes/marketing-hub-pro/automacoes.md`
- Reuniões de 16/07/2026, 05/08/2026 e 12/08/2026
