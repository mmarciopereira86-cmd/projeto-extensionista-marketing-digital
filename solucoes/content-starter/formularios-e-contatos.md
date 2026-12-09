# Formulários e Contatos

## 1. Objetivo

Este documento descreve os formulários e mecanismos de captação de informações apresentados no projeto do site da Clínica Dra. Luiza Lopes, desenvolvido no HubSpot Content Starter, e sua relação com o CRM utilizado pela equipe.

A documentação diferencia quatro fluxos identificados nas gravações:
1. formulário de interesse disponível no site;
2. chatbot de atendimento;
3. landing page de agendamento de avaliação com direcionamento para WhatsApp;
4. ficha de avaliação preenchida presencialmente em iPad.

Esses recursos possuem finalidades e comportamentos diferentes. Não devem ser tratados como se todos fossem um único formulário ou como se todos realizassem agendamento automático.

## 2. Fontes e registros consultados

A descrição considera principalmente:
- **16/06/2026 — [Platform Consulting] Treinamento fluxo de atendimento:** demonstração e teste do formulário do site, criação de contato no CRM, notificações, chatbot, landing page e ficha de avaliação.
- **29/10/2026 — [Sync] Dra Luiza Lopes & Hal Company 29_10:** revisão do formulário de agendamento de avaliação, informações de contato e comportamento de criação de contato no HubSpot.
- **05/11/2026 — [Sync] Dra Luiza Lopes & Hal Company 05_11:** apresentação da navegação, formulário e área de contato no site.
- **06/11/2026 — [Sync] Dra Luiza Lopes & Hal Company 0611:** treinamento de edição de páginas e módulos do site.

As gravações demonstram os comportamentos em datas específicas. A configuração e o funcionamento dos formulários na versão pública atual devem ser conferidos por novo teste.

## 3. Formulário de interesse do site

### 3.1 Finalidade

O formulário de interesse foi apresentado como um canal para que uma pessoa interessada em um procedimento enviasse seus dados à clínica por meio do site.

No treinamento de 16/06/2026, foi explicado que o preenchimento gerava automaticamente um contato no HubSpot e que a equipe poderia consultar o envio na caixa de entrada e no CRM.

### 3.2 Informações solicitadas

Durante o teste de 16/06/2026, foram preenchidos os seguintes dados:
- nome;
- telefone;
- e-mail;
- tipo ou área do procedimento de interesse.

A transcrição demonstra esses campos sendo preenchidos no exemplo de envio. A lista completa de campos obrigatórios e opcionais do formulário vigente deverá ser conferida diretamente no editor do HubSpot.

### 3.3 Comportamento demonstrado após o envio

Na demonstração de 16/06/2026, após o envio:
1. o registro do envio apareceu na área de formulários da caixa de entrada;
2. as informações preenchidas ficaram disponíveis para consulta;
3. um contato foi criado automaticamente no CRM;
4. a origem do contato apareceu como Formulário;
5. o status foi apresentado como Novo contato;
6. o interesse informado no formulário ficou associado ao registro;
7. a equipe pôde abrir o contato a partir da tela do envio.

O treinamento também mostrou que a notificação do envio poderia ser recebida por e-mail por usuários designados. Durante a sessão, houve orientação para conferir a pasta de mensagens secundárias/outros quando a notificação não fosse encontrada na caixa principal.

### 3.4 Responsabilidade da equipe após a criação

A criação automática do contato não eliminava todas as atividades manuais. No treinamento de 16/06/2026, foi orientado que a pessoa responsável pelo atendimento deveria:
- conferir o cadastro criado;
- atribuir o proprietário do contato à pessoa que assumiria o atendimento;
- verificar se telefone e e-mail estavam corretos;
- complementar as informações ainda não recebidas pelo formulário;
- seguir o processo interno de qualificação e acompanhamento.

A transcrição mostra explicitamente a orientação para atribuir o proprietário manualmente quando o contato criado pelo formulário ainda aparecia sem responsável.

### 3.5 Validação registrada

Foi realizado um teste de preenchimento durante o treinamento de 16/06/2026. A gravação mostra o envio do formulário, a chegada dos dados à área de formulários e a criação do contato no CRM.

**Situação documentada:** fluxo testado e demonstrado em 16/06/2026.

**Limite:** esse teste comprova o comportamento do formulário utilizado naquela sessão. Não comprova, isoladamente, que todos os formulários da versão atual do site publicado estejam conectados e funcionando da mesma forma.

## 4. Chatbot de atendimento

### 4.1 Finalidade e opções apresentadas

O chatbot foi apresentado como um mecanismo conversacional para orientar o visitante e coletar informações iniciais antes da intervenção da equipe.

Na reunião de 16/06/2026, foram demonstradas opções relacionadas a:
- agendar consulta ou solicitar atendimento;
- conhecer os procedimentos;
- falar com a clínica;
- identificar se a pessoa era paciente novo ou já atendido.

### 4.2 Informações coletadas no exemplo

Durante o teste demonstrado, o chatbot perguntou:
- se a pessoa era paciente novo ou já paciente;
- se desejava primeira consulta, avaliação ou procedimento;
- qual área ou categoria tinha interesse;
- nome;
- telefone;
- e-mail.

O exemplo incluiu uma escolha de área de interesse e a inserção dos dados de contato. A lista completa de perguntas e opções deve ser confirmada na configuração vigente do chatbot.

### 4.3 Criação e identificação do contato

Após o preenchimento das respostas, a gravação de 16/06/2026 mostra o contato criado no CRM com informações relacionadas ao chatbot:
- origem identificada como Chatbot;
- classificação apresentada como Novo contato;
- interesse indicado durante a conversa;
- dados de contato informados no atendimento.

A conversa também ficou registrada na caixa de entrada, com data, horário e histórico das respostas.

### 4.4 Conversas encerradas e consulta pela equipe

O treinamento explicou que, quando o chatbot concluía o atendimento automaticamente, a conversa aparecia na área de conversas fechadas da caixa de entrada, e não necessariamente na lista de conversas abertas.

A equipe foi orientada a consultar essa área para localizar o histórico e acessar o contato criado.

### 4.5 Limite do chatbot quanto ao agendamento

Durante o treinamento de 16/06/2026, uma participante perguntou se o chatbot conseguia marcar diretamente a consulta. A resposta registrada foi que não havia agendamento automático pelo chatbot naquele fluxo.

O visitante podia manifestar interesse e fornecer os dados, mas a equipe precisava entrar em contato — inclusive pelo WhatsApp — e realizar manualmente o agendamento.

**Situação documentada:** chatbot demonstrado e testado em cenário de treinamento.

**Limite:** a gravação não comprova que o chatbot tenha agendado consultas automaticamente; o agendamento era apresentado como etapa manual da equipe.

## 5. Landing page de agendamento de avaliação

Na reunião de 16/06/2026, foi apresentada uma landing page de agendamento de avaliação cujo botão direcionava a pessoa para o WhatsApp.

O fluxo descrito não correspondia ao formulário de interesse que criava um contato diretamente após o envio. A página coletava informações para encaminhar a pessoa ao canal de atendimento da clínica, conforme o comportamento apresentado na reunião.

Esse detalhe é importante: embora a página fosse chamada de agendamento de avaliação, a gravação esclarece que ela não realizava o agendamento automaticamente. O contato e a definição de horário dependiam da conversa com a equipe.

A reunião de 29/10/2026 também revisou o botão “Agendar avaliação” no site e demonstrou uma versão em que o visitante preenchia informações como telefone e e-mail, com criação automática de contato no HubSpot para acompanhamento da equipe.

A transcrição de outubro descreve o comportamento previsto para a versão revisada, mas não apresenta um teste completo de envio nessa mesma sessão.

**Situação documentada:** fluxo de direcionamento para WhatsApp demonstrado em junho; formulário e criação de contato apresentados na revisão do site em outubro.

**Validação necessária:** conferir o comportamento atualmente publicado e testar se o botão abre o formulário correto, se os dados são recebidos e se o contato é criado no CRM.

## 6. Ficha de avaliação preenchida presencialmente

No treinamento de 16/06/2026, também foi apresentada uma ficha de avaliação utilizada no atendimento presencial. A gravação descreve o acesso por iPad para preenchimento pela pessoa atendida durante a visita à clínica.

O envio dessa ficha era consultado pela equipe de forma semelhante a outros formulários:
- notificação por e-mail, conforme configuração demonstrada;
- registro na área de formulários da caixa de entrada;
- associação ou criação de contato no CRM, de acordo com o fluxo apresentado.

A ficha de avaliação presencial é distinta do formulário público de captação do site. Seu objetivo está relacionado à coleta de informações durante o atendimento na clínica.

Este documento não reproduz perguntas clínicas ou dados coletados pela ficha. O conteúdo deve permanecer protegido e disponível somente aos usuários autorizados.

## 7. Canais de notificação e consulta das submissões

No treinamento de 16/06/2026, foram demonstradas duas formas de acompanhar os envios de formulários:

1. **Notificação por e-mail:** usuários designados poderiam receber um aviso quando uma submissão fosse realizada.
2. **Caixa de entrada do HubSpot:** a equipe poderia consultar a área de formulários e visualizar os dados enviados.

Além disso, o contato criado podia ser localizado na área de CRM > Contatos.

A reunião mostrou que notificações poderiam não aparecer imediatamente na caixa principal de e-mail, sendo necessário conferir outras pastas. A orientação também tratou da definição dos usuários que deveriam receber os avisos.

A configuração atual dos destinatários e dos canais de notificação deve ser conferida no ambiente. Não se deve presumir que todos os integrantes da equipe recebam os mesmos avisos.

## 8. Relação entre formulários e CRM

Os registros de junho demonstram que o formulário e o chatbot podiam criar contatos e atribuir informações de origem e interesse.

| Canal de entrada | Origem apresentada no CRM | Informações demonstradas | Encaminhamento após a entrada |
|---|---|---|---|
| Formulário do site | Formulário | Nome, telefone, e-mail e interesse/procedimento | Contato criado; equipe confere dados e atribui proprietário |
| Chatbot | Chatbot | Tipo de paciente, motivo ou área de interesse, nome, telefone e e-mail | Contato criado e conversa registrada; equipe dá continuidade ao atendimento |
| Landing page de avaliação (fluxo apresentado em junho) | Direcionamento para WhatsApp | Dados informados no percurso de contato | Conversa continuada pelo WhatsApp; agendamento manual |
| Ficha de avaliação em iPad | Envio de formulário | Informações preenchidas presencialmente | Equipe consulta o envio e atualiza/complementa o cadastro |

A tabela descreve os exemplos apresentados nas reuniões e não substitui a conferência de cada formulário ou integração atualmente ativa.

## 9. Privacidade, preferências de comunicação e tratamento dos dados

O treinamento de 16/06/2026 explicou que a criação de um contato no CRM não significava que todas as modalidades de comunicação estivessem automaticamente autorizadas.

A equipe recebeu orientação para conferir as preferências e assinaturas de comunicação do contato, especialmente para mensagens de WhatsApp e e-mail marketing. O treinamento relacionou esse cuidado às regras de consentimento e à legislação brasileira de proteção de dados pessoais.

Para a documentação e as capturas públicas, devem ser observados os seguintes cuidados:
- não publicar nomes, telefones ou e-mails reais;
- não reproduzir respostas de fichas de avaliação ou informações clínicas;
- não publicar documentos, identificadores pessoais ou histórico de atendimento;
- não incluir links administrativos, credenciais ou tokens;
- utilizar registros de teste ou capturas integralmente anonimizadas;
- não presumir consentimento promocional a partir do simples preenchimento do formulário.

A gestão de preferências e assinaturas deve ser descrita e validada no processo de CRM e marketing, sem confundir a coleta de dados do formulário com a autorização para qualquer comunicação.

## 10. Testes e validações registrados

| Data | Recurso | Teste ou demonstração | Resultado documentado |
|---|---|---|---|
| 16/06/2026 | Formulário de interesse do site | Preenchimento de dados e envio durante o treinamento | Envio apareceu na caixa de entrada e contato foi criado no CRM |
| 16/06/2026 | Notificação de formulário | Conferência da notificação por e-mail | Orientação sobre recebimento e localização da mensagem em outras pastas |
| 16/06/2026 | Chatbot | Simulação de atendimento, coleta de dados e encerramento da conversa | Contato e histórico foram apresentados no HubSpot |
| 16/06/2026 | Landing page de avaliação | Demonstração do direcionamento para WhatsApp | Fluxo dependia de atendimento humano para continuidade e agendamento |
| 16/06/2026 | Ficha de avaliação em iPad | Demonstração do preenchimento presencial e consulta do envio | Formulário apresentado na caixa de entrada para a equipe |
| 29/10/2026 | Formulário de avaliação do site revisado | Apresentação do formulário e do comportamento de criação de contato | Comportamento descrito na reunião; teste completo de envio não registrado nessa sessão |
| 05/11/2026 | Formulário e área de contato | Revisão da seção de contato e da navegação do site | Elementos apresentados na versão avaliada |

## 11. Validação necessária na versão pública atual

Como o responsável pelo projeto confirmou posteriormente que o site foi publicado, os formulários e canais de contato devem ser conferidos diretamente na versão pública atual.

Roteiro de validação:
1. acessar o site publicado e localizar o formulário de avaliação;
2. realizar um envio utilizando dados de teste autorizados;
3. confirmar que a submissão aparece na área de formulários;
4. verificar se o contato correspondente é criado no CRM;
5. conferir origem e interesse registrados;
6. confirmar se a notificação chega aos destinatários atuais;
7. verificar se o contato recebe proprietário ou se a atribuição continua manual;
8. testar os botões de WhatsApp e os demais links de contato;
9. testar se o chatbot registra corretamente a conversa e as informações;
10. conferir se o fluxo de agendamento continua sendo realizado pela equipe, quando aplicável.

Os resultados desse roteiro deverão ser registrados com data, identificação do teste e captura anonimizada. Até que a conferência seja feita, não se deve afirmar que todos os formulários e integrações atuais estão validados.

## 12. Evidências relacionadas

As evidências autorizadas deverão ser organizadas em:
- evidencias/01-site-institucional/formularios/;
- evidencias/01-site-institucional/contatos/;
- evidencias/01-site-institucional/chatbot/.

Registros de referência:
- **16/06/2026:** treinamento fluxo de atendimento, com teste do formulário, chatbot, caixa de entrada e ficha de avaliação;
- **29/10/2026:** revisão do formulário de avaliação e da seção de contato do site;
- **05/11/2026:** apresentação da navegação e dos elementos de formulário e contato.

As gravações completas permanecem no ambiente autorizado de Teams/SharePoint. O GitHub deverá conter somente capturas aprovadas e anonimizadas.

## 13. Síntese

Os registros do projeto demonstram diferentes formas de entrada e encaminhamento de contatos. O formulário de interesse do site foi testado em 16/06/2026 e gerou automaticamente um contato no CRM, com origem e interesse registrados. O chatbot também foi demonstrado como mecanismo de coleta de informações, criação de contato e registro do histórico da conversa.

A landing page de avaliação apresentada em junho direcionava o visitante ao WhatsApp e não realizava o agendamento automaticamente. A ficha preenchida presencialmente em iPad constituía outro formulário, destinado à rotina interna de atendimento.

Na revisão do site em 29/10/2026, foi apresentado um formulário de avaliação com criação de contato no HubSpot. A integração e o funcionamento da versão pública atual ainda devem ser revalidados por teste. Em todos os casos, a criação de contato não elimina a necessidade de conferência, atribuição de responsável, atualização do cadastro e respeito às preferências de comunicação da pessoa atendida.