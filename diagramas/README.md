# Diagramas

Esta pasta reúne diagramas funcionais do projeto extensionista desenvolvido para a Clínica Dra. Luiza Lopes. Os diagramas foram elaborados a partir da documentação técnica, das gravações e transcrições de reuniões e dos testes descritos no repositório.

## Índice

| Arquivo | Conteúdo |
|---|---|
| [01 — Visão funcional da solução](01-visao-funcional-da-solucao.md) | Relação entre Content Starter, Marketing Hub Pro, Sales Hub Starter, canais e equipe |
| [02 — Fluxo de captação de contatos](02-fluxo-de-captacao-de-contatos.md) | Entrada por formulário, chatbot e direcionamento ao WhatsApp |
| [03 — Fluxo de consulta e acompanhamento](03-fluxo-de-consulta-e-acompanhamento.md) | Agendamento, confirmação, reagendamento, falta, realização e satisfação |
| [04 — Fluxo de conclusão de protocolos](04-fluxo-de-conclusao-de-protocolos.md) | Controle manual de sessões e condição de envio da mensagem de conclusão |

## Como interpretar os diagramas

- Os diagramas representam processos funcionais e responsabilidades observados nas reuniões e treinamentos.
- As anotações com datas identificam quando o comportamento foi demonstrado ou testado.
- As etapas descritas como manuais dependem de ação da equipe da clínica.
- As condições automáticas são apresentadas conforme o comportamento explicado ou testado nos registros consultados.
- Os fluxos não representam uma exportação das configurações ativas do HubSpot nem uma arquitetura técnica de APIs, infraestrutura ou integrações internas.

## Critérios de documentação

Os diagramas foram construídos para diferenciar:
- origem e destino das informações;
- canais de entrada;
- atores e responsabilidades;
- gatilhos e condições;
- ações automáticas demonstradas;
- etapas manuais;
- pontos de validação e limitações conhecidas.

Quando uma funcionalidade foi apenas demonstrada em reunião, isso é indicado no texto de apoio. Demonstração ou teste histórico não significa que a funcionalidade esteja ativa, inalterada ou validada na conta atual.

## Pontos que exigem validação

1. Repetir os testes de formulários e chatbot na versão pública atual do site.
2. Confirmar a URL pública e a data exata da publicação do site.
3. Conferir no HubSpot os gatilhos, as condições, os atrasos e as ações dos workflows atuais.
4. Confirmar o prazo atualmente configurado para a mensagem de pós-consulta.
5. Testar o link de avaliação em dispositivos móveis.
6. Confirmar a lógica vigente do fluxo de conclusão de protocolos.

## Privacidade

Não inserir dados pessoais, clínicos, financeiros ou comerciais nos diagramas. As capturas de tela eventualmente associadas a estes arquivos devem ser autorizadas e anonimizadas. Gravações completas e materiais internos permanecem nos ambientes autorizados de Teams e SharePoint.
