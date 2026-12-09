# 02 — Fluxo de captação de contatos

## Objetivo

Representar os canais de entrada de interessados documentados no projeto e o que acontece depois que as informações chegam ao HubSpot.

O fluxo diferencia formulário, chatbot e direcionamento ao WhatsApp, pois esses canais não possuem o mesmo comportamento.

## Diagrama

```mermaid
flowchart TD
    INICIO["Pessoa acessa o site institucional"]

    INICIO --> CANAL{"Qual canal de contato utiliza?"}

    CANAL --> FORM["Formulário de interesse"]
    FORM --> ENVIO["Pessoa informa nome, telefone, e-mail e interesse"]
    ENVIO --> SUB["Submissão aparece na área de formulários"]
    SUB --> CFORM["Contato criado no CRM"]
    CFORM --> OFORM["Origem: Formulário\nClassificação inicial: Novo contato"]

    CANAL --> BOT["Chatbot de atendimento"]
    BOT --> PERG["Chatbot coleta tipo de paciente, interesse e dados de contato"]
    PERG --> HIST["Conversa registrada na caixa de entrada"]
    HIST --> CBOT["Contato criado no CRM"]
    CBOT --> OBOT["Origem: Chatbot\nClassificação inicial: Novo contato"]

    CANAL --> CTA["Botão de avaliação direciona ao WhatsApp"]
    CTA --> CONV["Pessoa inicia conversa com a clínica"]
    CONV --> MANUAL["Equipe dá continuidade e combina o atendimento"]

    OFORM --> EQUIPE["Equipe confere os dados do contato"]
    OBOT --> EQUIPE
    EQUIPE --> VALIDAR["Verificar telefone, e-mail e interesse"]
    VALIDAR --> OWNER["Atribuir proprietário e complementar o cadastro"]
    OWNER --> QUALIF["Qualificar e encaminhar para atendimento"]
    QUALIF --> AGENDAR["Agendamento realizado pela equipe"]

    MANUAL --> AGENDAR
    AGENDAR --> FIM["Contato segue para o processo de atendimento"]
```

## Descrição dos canais

### Formulário de interesse

No treinamento de 16/06/2026, foi realizado um envio de teste. A submissão apareceu na área de formulários e um contato foi criado no CRM com origem Formulário e classificação inicial como Novo contato. O interesse informado também ficou associado ao registro.

Depois da criação automática, a equipe ainda precisava conferir os dados, atribuir o proprietário e complementar as informações necessárias.

### Chatbot

No teste de 16/06/2026, o chatbot coletou informações sobre o tipo de paciente e o interesse de atendimento, além de nome, telefone e e-mail. A conversa ficou registrada na caixa de entrada e o contato apareceu no CRM com origem Chatbot.

Quando o atendimento era encerrado pelo chatbot, a conversa podia ser consultada na área de conversas fechadas.

O chatbot demonstrado coletava a solicitação, mas **não realizava o agendamento automático da consulta**. A equipe precisava continuar o contato e combinar o horário.

### Botão ou página com direcionamento ao WhatsApp

Na demonstração de 16/06/2026, a página de avaliação direcionava a pessoa ao WhatsApp. O agendamento dependia da continuidade da conversa com a equipe.

Na revisão de 29/10/2026, também foi apresentado um formulário revisado com criação de contato no HubSpot. A gravação dessa reunião não registra um teste completo de envio. Por isso, o comportamento publicado atualmente precisa ser conferido.

## Situação de validação

| Canal | Evidência registrada | Limite |
|---|---|---|
| Formulário do site | Envio de teste e criação de contato em 16/06/2026 | Repetir o teste na versão pública atual |
| Chatbot | Coleta de dados, registro da conversa e criação de contato em 16/06/2026 | Confirmar comportamento e encaminhamento atuais |
| Direcionamento ao WhatsApp | Fluxo apresentado em 16/06/2026 | Testar botão, formulário e destino na versão pública |
| Atribuição de proprietário | Orientação para execução pela equipe | Não representar como automática |

## Fontes internas

- `solucoes/content-starter/formularios-e-contatos.md`
- `solucoes/sales-hub-starter/automacoes.md`
- `documentacao/14-validacao-e-resultados.md`
- Reunião de 16/06/2026 — [Platform Consulting] Treinamento fluxo de atendimento
- Reuniões de 29/10/2026 e 05/11/2026 — revisão do site
