# 01 — Visão funcional da solução

## Objetivo

Representar a relação funcional entre as soluções utilizadas no projeto extensionista da Clínica Dra. Luiza Lopes, os canais digitais e as atividades da equipe.

Este desenho é uma visão funcional de alto nível. Não representa arquitetura física, APIs, infraestrutura, sincronização técnica detalhada ou configuração interna de cada produto.

## Diagrama

```mermaid
flowchart TB
    VIS["Visitante ou pessoa interessada"]

    subgraph HS["Soluções HubSpot utilizadas"]
        WEB["Content Starter\nSite institucional"]
        CRM["Sales Hub Starter\nCRM, contatos, empresas e pipelines"]
        MKT["Marketing Hub Pro\nSegmentação, campanhas e comunicação"]
    end

    subgraph CANAIS["Canais de comunicação"]
        WA["WhatsApp"]
        META["Meta Business\nModelos e aprovação de mensagens"]
    end

    subgraph EQUIPE["Equipe da clínica"]
        TRIAGEM["Conferir dados e interesse"]
        OWNER["Atribuir responsável e qualificar contato"]
        AGENDA["Combinar e registrar agendamento"]
        ROTINA["Atualizar procedimentos, protocolos e registros"]
    end

    VIS --> WEB
    WEB --> FORM["Formulário de interesse"]
    WEB --> BOT["Chatbot"]
    WEB --> CTA["Botão ou chamada para WhatsApp"]

    FORM -->|"Contato criado no teste de 16/06/2026"| CRM
    BOT -->|"Contato e conversa demonstrados em 16/06/2026"| CRM
    CTA --> WA
    WA --> EQUIPE

    CRM -->|"Base de contatos e critérios de segmentação"| MKT
    MKT -->|"Campanhas e comunicações conforme configuração"| WA
    META -.->|"Modelos sujeitos à aprovação e disponibilidade"| MKT

    CRM --> TRIAGEM
    TRIAGEM --> OWNER
    OWNER --> AGENDA
    AGENDA --> ROTINA
    ROTINA --> CRM
```

## Leitura do diagrama

- **Content Starter:** utilizado para desenvolver, editar e publicar o site institucional.
- **Sales Hub Starter:** utilizado para organizar o CRM, os contatos, as empresas, os negócios e os pipelines.
- **Marketing Hub Pro:** utilizado em atividades de segmentação, campanhas de e-mail e comunicação.
- **Formulário e chatbot:** nos testes registrados em 16/06/2026, ambos foram apresentados como canais capazes de criar contatos no CRM e registrar a origem correspondente.
- **Equipe da clínica:** permanece responsável por conferir os dados, atribuir o proprietário, qualificar o interessado e conduzir o agendamento.
- **WhatsApp e Meta Business:** aparecem como canais e recursos externos relacionados à comunicação e aos modelos de mensagem.

## Situação e limites das evidências

1. O site institucional foi confirmado pelo responsável pelo projeto como publicado e em funcionamento. A URL pública e a data exata da publicação ainda precisam ser registradas.
2. O teste de formulário e chatbot ocorreu em 16/06/2026. Esse registro histórico não comprova, isoladamente, que todos os formulários e integrações da versão pública atual continuam funcionando.
3. A ligação entre as soluções é apresentada em nível funcional. O diagrama não presume integrações técnicas específicas além dos comportamentos demonstrados.
4. A preparação de um modelo de WhatsApp não comprova sua aprovação pela Meta nem a existência de um workflow ativo.
5. Atribuição de responsável, qualificação e agendamento são representados como atividades da equipe, não como ações automáticas.

## Fontes internas

- `documentacao/04-ferramentas-e-plataformas.md`
- `documentacao/05-implantacao-hubspot.md`
- `solucoes/content-starter/formularios-e-contatos.md`
- `solucoes/marketing-hub-pro/automacoes.md`
- `solucoes/sales-hub-starter/automacoes.md`
