# 07 — Marketing Digital e Comunicação

## 1. Objetivo

Este documento consolida as atividades de marketing digital e comunicação registradas durante o projeto da Clínica Dra. Luiza Lopes, com foco na utilização do **HubSpot Marketing Hub Pro**.

São descritas atividades de segmentação de contatos, campanhas de e-mail, pontuação de leads, comunicação por WhatsApp, orientação sobre redes sociais e anúncios, acompanhamento de métricas e recursos de inteligência artificial apresentados em teste.

A documentação foi elaborada a partir das reuniões de 13/05/2026, 03/06/2026, 25/06/2026, 26/06/2026, 06/08/2026, 11/08/2026 e 23/09/2026, além dos documentos técnicos específicos desta solução.

O texto distingue orientação, demonstração, configuração apresentada, teste e envio iniciado. Não presume que uma atividade demonstrada tenha sido publicada, aprovada ou mantida em operação contínua.

## 2. Ferramentas e frentes relacionadas

| Ferramenta ou recurso | Utilização documentada |
|---|---|
| HubSpot Marketing Hub Pro | Segmentação de contatos, campanhas de e-mail, pontuação de leads e relatórios relacionados ao marketing |
| HubSpot CRM | Consulta de dados e atividades de contatos, origem, engajamento e interação com campanhas |
| Modelos de WhatsApp integrados à Meta | Preparação de mensagens utilitárias para lembretes e reagendamento |
| Instagram profissional | Consulta de mensagens diretas, publicações, métricas e orientação sobre impulsionamento |
| Gerenciador de Anúncios da Meta | Demonstração de criação e configuração de campanhas pagas |
| Recursos de anúncios conectados ao HubSpot | Consulta de métricas provenientes de contas de anúncios conectadas |
| Ferramentas de inteligência artificial | Demonstração de um agente de atendimento por WhatsApp em fase de testes e uso de prompt auxiliar para criação de e-mails em HTML |

A solução HubSpot confirmada para a frente de marketing foi o Marketing Hub Pro. Entretanto, Instagram, Meta Ads e WhatsApp aparecem também como plataformas ou canais externos. A existência de relatórios conectados ao HubSpot não significa que todos os anúncios tenham sido criados ou pagos dentro do Marketing Hub Pro.

## 3. Segmentação e organização dos contatos

### 3.1 Estrutura de listas e pastas

Na reunião de implementação de 13/05/2026, foi apresentada a área de listas e segmentos do HubSpot. Na tela demonstrada havia:
- 46 listas no total;
- 38 listas de contatos;
- 8 listas de negócios.

As listas estavam organizadas em pastas relacionadas a:
- reativação de pacientes;
- aniversários;
- interesse em procedimentos;
- interesse do paciente;
- controle financeiro;
- procedimentos;
- acompanhamento de clientes.

Esses quantitativos representam a tela apresentada em 13/05/2026, não um inventário atual da conta.

### 3.2 Aniversariantes

Na mesma reunião, foram demonstradas listas de aniversariantes organizadas por mês e uma lista geral para consulta por período.

A lista mensal de janeiro, por exemplo, apresentava 146 registros na tela. As colunas mostradas incluíam nome, data de nascimento, telefone, identificação de paciente e tipo de procedimento.

A lista tinha finalidade de consulta e organização. A clínica perguntou se seria possível enviar uma mensagem de aniversário automaticamente, mas foi explicado que isso exigiria um workflow e um modelo de mensagem específico.

Também foi alertado que a lista por data de nascimento não filtrava, por si só, somente pacientes. Por isso, não havia recomendação de ativar um envio automático sem antes distinguir pacientes de outros contatos.

**Situação documentada:** listas mensais de aniversariantes demonstradas; automação de mensagens de aniversário não comprovada como configurada naquela reunião.

### 3.3 Reativação de pacientes e acompanhamento

Na reunião de 13/05/2026, foram apresentadas listas de reativação com referências a períodos de:
- 60 dias;
- 90 dias;
- 120 dias.

Também foi demonstrada uma lista de pacientes sem histórico de consulta. Os filtros consideravam a ausência de informações de última consulta e data/hora da consulta.

A explicação foi que as listas acompanhavam as alterações realizadas nos contatos: ao atualizar histórico, data de consulta ou classificação, os registros poderiam entrar ou sair dos segmentos correspondentes.

A cadência e as regras dos workflows de reativação estão detalhadas em [solucoes/marketing-hub-pro/automacoes.md](../solucoes/marketing-hub-pro/automacoes.md). A existência de uma lista não significa que uma mensagem tenha sido enviada automaticamente a todos os registros nela contidos.

### 3.4 Interesse em procedimentos e acompanhamento de clientes

Também foram apresentadas pastas destinadas a interesses em procedimentos e acompanhamento de clientes. A finalidade era localizar contatos de acordo com os interesses registrados no CRM e apoiar ações de relacionamento.

As gravações consultadas não apresentam a relação completa dos nomes de todas as listas, os critérios individuais de cada procedimento ou a quantidade de registros de cada segmento. Por isso, não são inventadas listas específicas ou filtros que não estejam documentados.

### 3.5 Contatos de marketing e contatos não destinados a marketing

Na reunião de 26/06/2026, foi explicada a diferença entre contatos de marketing e contatos não destinados a campanhas.

Na tela apresentada naquele momento:
- o limite da conta era de 2.000 contatos de marketing;
- aproximadamente 1.713 estavam sendo utilizados;
- foram mencionados 61 registros identificados como pacientes ativos na base analisada.

A orientação foi classificar adequadamente os leads e contatos que poderiam participar de ações de marketing e distinguir os pacientes e outros registros que não deveriam ocupar esse limite, conforme o processo apresentado à equipe.

Esses números correspondem à situação exibida em 26/06/2026 e não representam o limite, o consumo ou a classificação atual da conta.

### 3.6 Qualidade e higienização da base

Na reunião de 26/06/2026, foram identificados problemas na base importada do sistema anterior, incluindo:
- 636 registros sem endereço de e-mail;
- números de telefone repetidos em contatos diferentes;
- dados cadastrais que precisavam de conferência;
- dúvidas na identificação de leads e pacientes.

A orientação foi continuar a revisão utilizando a planilha de referência e atualizar os dados diretamente no HubSpot. A planilha não sincronizava automaticamente as alterações com o CRM.

A documentação registra a necessidade de higienização, mas não afirma que todos os registros tenham sido corrigidos ou classificados integralmente.

Os detalhes dos segmentos, seus filtros e a rotina de revisão estão em [solucoes/marketing-hub-pro/segmentacao-de-contatos.md](../solucoes/marketing-hub-pro/segmentacao-de-contatos.md).

## 4. Pontuação de leads (Lead Scoring)

### 4.1 Demonstração de 06/08/2026

No treinamento de 06/08/2026, foram apresentadas duas pontuações:
- **Valor do Paciente:** relacionada à quantidade de procedimentos realizados e aos valores registrados;
- **Conversão:** relacionada ao preenchimento de dados, ao interesse demonstrado, à interação com o site e ao status da consulta.

O responsável explicou que as pontuações eram atualizadas automaticamente conforme as propriedades e os registros do CRM fossem alimentados.

### 4.2 Valor do Paciente

As regras verbalmente identificadas na gravação incluíam:

| Critério | Pontuação apresentada |
|---|---:|
| 1 procedimento concluído | 10 pontos |
| De 2 a 4 procedimentos concluídos | 20 pontos |
| 5 procedimentos | 30 pontos |
| Valor abaixo de R$ 2.000 | 5 pontos |
| Valor a partir de R$ 2.000 e abaixo de R$ 5.000 | 15 pontos |

A transcrição apresenta as faixas financeiras seguintes com reconhecimento de voz inconsistente. Esses limites não são reproduzidos como regras confirmadas. Também não está detalhado se as pontuações por quantidade de procedimentos eram cumulativas ou aplicadas por faixa.

### 4.3 Conversão

Entre os critérios demonstrados estavam:
- nome e sobrenome preenchidos;
- e-mail e telefone preenchidos;
- interesse demonstrado;
- interação ou clique no site;
- status da consulta definido como Agendado.

Também foram apresentadas penalizações:
- cancelamento de consulta: redução de 5 pontos;
- falta à consulta: redução de 15 pontos.

Foi mostrada uma escala de classificação ABC, incluindo um exemplo de contato na faixa A3. Os limites numéricos da escala não foram identificados com segurança na transcrição.

### 4.4 Classificação de fidelidade não é o mesmo que Lead Scoring

Na mesma reunião, foi demonstrada separadamente uma classificação de pacientes em categorias Bronze, Prata, Ouro e VIP, relacionada aos valores registrados no histórico.

Essa classificação de fidelidade não deve ser confundida com as duas pontuações “Valor do Paciente” e “Conversão”. Os limites completos de cada categoria devem ser consultados na configuração atual.

### 4.5 Limites de interpretação

A gravação comprova a apresentação de critérios e exemplos de atualização automática naquela data. Não comprova precisão preditiva, aumento de conversão ou melhoria de resultado comercial atribuível ao score.

A pontuação também depende da qualidade dos dados registrados: procedimentos, valores, interesse, informações cadastrais e situação da consulta precisam estar corretos.

Os critérios detalhados e os pontos que precisam ser conferidos estão em [solucoes/marketing-hub-pro/lead-scoring.md](../solucoes/marketing-hub-pro/lead-scoring.md).

## 5. Campanhas de e-mail marketing

### 5.1 Treinamentos de junho

Os treinamentos de 25/06/2026 abordaram:
- escolha entre e-mail destinado a listas e e-mail individual;
- seleção e personalização de modelos;
- edição de títulos, textos, imagens, banners, botões e links;
- configuração de remetente, assunto e pré-visualização;
- seleção de lista e tipo de assinatura;
- associação do e-mail a uma campanha;
- visualização em computador e celular;
- consulta de métricas no nível da campanha e no registro individual do contato.

Durante treinamento de 06/08/2026, foi mencionado que a biblioteca apresentava 54 modelos padrão da HubSpot e que havia 35 modelos personalizados preparados de acordo com a identidade visual da clínica e seus procedimentos. Esses quantitativos são os informados durante aquela sessão, não um inventário atualizado da biblioteca.

### 5.2 Estrutura e personalização dos e-mails

A estrutura de referência demonstrada incluía:
1. logotipo;
2. banner ou imagem principal;
3. título;
4. texto de apoio;
5. chamada para ação (CTA);
6. informações sobre benefícios ou serviços;
7. rodapé com assinatura e links.

A orientação foi adaptar o conteúdo ao tema da campanha, manter a identidade visual da clínica e evitar excesso de texto quando a imagem principal já apresentasse as informações necessárias.

### 5.3 Prompt auxiliar para criação de e-mail em HTML

No treinamento de 25/06/2026, foi demonstrado um prompt auxiliar para gerar o código HTML de um e-mail de marketing com base na identidade visual da clínica, incluindo logotipo, cores, fontes, tom de voz, tratamentos e chamadas para ação.

O fluxo demonstrado utilizava uma ferramenta de inteligência artificial para gerar o HTML e depois inserir o código no editor do HubSpot. Esse recurso foi apresentado como apoio à produção de conteúdo; não deve ser confundido com uma funcionalidade nativa de automação do Marketing Hub Pro.

### 5.4 Consulta de métricas

Os relatórios demonstrados em junho incluíam:
- mensagens enviadas;
- mensagens entregues;
- rejeições;
- visualizações ou aberturas;
- data e horário de abertura;
- cliques;
- respostas;
- cancelamentos de assinatura;
- cliques por link.

Também foi demonstrada a consulta da atividade de e-mail diretamente no registro do contato, permitindo verificar se uma pessoa específica recebeu, abriu ou clicou em uma mensagem.

Em uma campanha anterior intitulada “Dia dos Namorados”, a tela apresentou aproximadamente 15,3% de visualizações/leitura. A transcrição não permite confirmar todos os totais de envio e entrega. Esse número é um exemplo histórico apresentado no treinamento, não o resultado da campanha de setembro.

### 5.5 Campanha “Condições especiais” — 23/09/2026

A reunião de 23/09/2026 documentou a preparação de uma campanha promocional identificada como “Condições especiais”, utilizando um modelo da categoria “Oferta e desconto”.

Durante a sessão, foram realizados ou revisados:
- substituição e posicionamento da imagem principal;
- inclusão e ajuste do logotipo;
- adequação das cores e do contraste;
- organização dos textos e da peça promocional;
- configuração do assunto e do texto de pré-visualização;
- identificação do remetente;
- escolha do tipo de assinatura “Promoções e ofertas”;
- seleção da lista de destinatários;
- revisão dos links e do botão principal.

Entre os tratamentos discutidos para a campanha estavam limpeza de pele, bioestimuladores para rosto e glúteo e fios de PDO. A validade da oferta foi informada como até 30/09/2026.

O assunto escolhido durante a reunião foi: **“Condições especiais em tratamentos selecionados na clínica.”**

A lista selecionada foi “Contatos de e-mail marketing”, que apresentava 1.610 registros na tela.

### 5.6 Testes e envio registrados

Antes do envio, a equipe conferiu a visualização do e-mail como destinatário. O botão principal foi testado e direcionava para o fluxo de contato/agendamento pelo WhatsApp.

Após a confirmação da campanha, o processo de envio foi iniciado e a tela indicou processamento. Durante a reunião, foi recebida uma mensagem no endereço utilizado para o teste e sua apresentação foi conferida.

A transcrição apresenta um quantitativo ambíguo na etapa de confirmação do envio. Portanto:
- 1.610 corresponde ao tamanho da lista selecionada;
- o processo de envio foi iniciado;
- uma mensagem de teste foi recebida durante a reunião;
- o total efetivamente enviado e entregue não pode ser confirmado pela transcrição.

Para apresentar resultados completos, é necessário consultar o relatório final da campanha no HubSpot.

Os detalhes da preparação, dos testes e dos resultados a conferir estão em [solucoes/marketing-hub-pro/campanhas-de-email.md](../solucoes/marketing-hub-pro/campanhas-de-email.md).

## 6. WhatsApp e modelos integrados à Meta

No treinamento de 03/06/2026, foi demonstrada a área de modelos de mensagens do WhatsApp no ambiente HubSpot, com acesso aos modelos da Meta.

Foram criados e editados modelos utilitários relacionados a:
- lembrete de consulta;
- lembrete de protocolo;
- reagendamento.

A demonstração envolveu variáveis para personalizar as mensagens com informações como nome, data e horário, profissional e tipo de protocolo ou procedimento.

Os modelos foram preparados e submetidos para análise da Meta. A aprovação foi explicada como uma etapa necessária para que o modelo aparecesse como ativo e pudesse ser utilizado no HubSpot.

A gravação comprova a preparação dos modelos, mas não comprova que todos tenham sido aprovados, publicados ou utilizados continuamente.

Na campanha de e-mail de 23/09/2026, também foi testado um botão direcionado ao WhatsApp da clínica.

## 7. Redes sociais e anúncios

### 7.1 Treinamento de 03/06/2026

A gravação “Treinamento Redes Sociais”, de 03/06/2026, registra orientação sobre impulsionamento de publicações pelo Instagram profissional e configuração de campanhas pelo Gerenciador de Anúncios da Meta.

Foram abordados:
- objetivos de campanha, como visitas ao perfil, tráfego e mensagens;
- formatos como Reels, Stories, carrossel e publicações estáticas;
- seleção de público e localização;
- interesses e segmentação;
- orçamento diário e período de veiculação;
- chamadas para ação direcionadas ao WhatsApp ou ao site;
- diferenças entre conteúdo de engajamento e campanhas voltadas à captação de contatos.

O Instagram foi apresentado como alternativa mais simples para impulsionar publicações existentes. O Gerenciador de Anúncios foi apresentado como opção com maior controle de segmentação e configuração.

A gravação registra orientação e demonstração. Não comprova que uma nova campanha tenha sido publicada durante o treinamento ou que tenha alcançado determinado resultado.

### 7.2 Mensagens diretas e criação de contato

No treinamento de 06/08/2026, foi demonstrada a consulta de mensagens diretas, comentários e menções do Instagram na área social conectada ao HubSpot.

Quando uma pessoa demonstrasse interesse real por mensagem direta, a equipe poderia criar um contato no CRM a partir daquela interação, registrar a origem como Instagram, classificar inicialmente como Lead e atribuir um responsável quando necessário.

O responsável reforçou que esse cadastro deveria ser realizado quando existisse interesse concreto, e não para toda pessoa que apenas comentasse ou visualizasse uma publicação.

### 7.3 Relatórios de redes sociais e anúncios

Na reunião de 06/08/2026, foram demonstrados relatórios de Instagram com filtros por conta e período. Em uma visualização selecionada entre os dias 1º e 6 do mês, foram mencionados exemplos de audiência próxima de 50 mil, 35 publicações no mês, cerca de 3 mil interações, 7 compartilhamentos e impressões próximas de 70 a 80 mil na semana exibida. Na mesma tela, foi informado que a métrica de cliques ainda não estava sendo medida.

Na área de anúncios conectados, foram apresentados relatórios de investimento por anúncio e período, impressões, envolvimentos, cliques, taxa de cliques e custo por clique. Também foi mencionado um alcance acumulado próximo de quatro milhões de pessoas desde o início do período apresentado na tela.

Esses números são exemplos históricos das visualizações abertas no treinamento de 06/08/2026. Não representam indicadores atuais, resultados de uma campanha específica ou retorno comprovado sobre investimento.

A criação e o pagamento dos anúncios eram realizados na plataforma da Meta; o HubSpot foi demonstrado como recurso de consulta e acompanhamento de informações provenientes da conta conectada.

## 8. Recursos de inteligência artificial

Na reunião de 26/06/2026, foi apresentado um agente de inteligência artificial para atendimento pelo WhatsApp. Naquele momento, o recurso ainda estava em fase de testes e foram relatadas situações em que a resposta automática poderia se sobrepor à interação humana.

Foi discutida a necessidade de permitir que um atendente assumisse a conversa e interrompesse a resposta automática quando necessário. O responsável pelo projeto informou que ainda seriam realizados ajustes e novos testes.

O agente de IA é registrado como recurso apresentado em fase de testes em 26/06/2026. Não há comprovação suficiente, nesse registro, de implantação final, estabilidade ou operação contínua.

O chatbot de captação do site e as automações de consultas são descritos nos documentos de Content Starter e de processos/CRM, pois não devem ser confundidos com esse agente de IA experimental.

## 9. Automações e relação com o CRM

As atividades de marketing se relacionavam a propriedades e processos do CRM, especialmente:
- origem do contato;
- tipo de contato;
- fase do ciclo de vida;
- status do lead;
- interesse em procedimentos;
- atividade de e-mail;
- visitas ao site;
- pontuação de leads;
- preferências e assinaturas de comunicação.

Alguns workflows combinavam atualização de propriedades do CRM com envio de mensagens. O documento de automações do Marketing Hub Pro registra os fluxos de comunicação e relacionamento demonstrados, distinguindo gatilhos manuais e automáticos.

As automações operacionais de procedimentos, consultas, contas a pagar, contas a receber e estoque são tratadas nos documentos de Sales Hub Starter e no inventário geral de automações. Não devem ser classificadas automaticamente como automações exclusivas de marketing.

## 10. Indicadores e relatórios

Os treinamentos apresentaram métricas e formas de análise para:
- campanhas de e-mail;
- atividade de e-mail por contato;
- formulários e envios;
- redes sociais;
- anúncios conectados;
- tráfego de pesquisa;
- campanhas associadas a ativos de marketing.

Entre os indicadores demonstrados estavam entrega, rejeições, visualizações, cliques, respostas, cancelamentos de assinatura, impressões, interações, investimento, alcance, CTR, CPC, envios de formulário e origem do tráfego.

O responsável pelo projeto informou a existência de 13 painéis no total. Esses painéis abrangem diferentes áreas do projeto, incluindo marketing, CRM, atendimento, procedimentos e financeiro. Portanto, não se deve afirmar que os 13 pertencem exclusivamente ao Marketing Hub Pro.

Os nomes, filtros, fontes e resultados dos relatórios devem ser conferidos no ambiente atual. A descrição consolidada está em [solucoes/marketing-hub-pro/indicadores-de-marketing.md](../solucoes/marketing-hub-pro/indicadores-de-marketing.md) e em [12-relatorios-e-indicadores.md](12-relatorios-e-indicadores.md).

## 11. Cronologia das atividades de marketing

| Data | Registro | Atividade documentada |
|---|---|---|
| 13/05/2026 | Implementação HubSpot | Listas, segmentação, aniversariantes, reativação e organização de contatos |
| 03/06/2026 | Treinamento Redes Sociais | Modelos utilitários de WhatsApp, Instagram e Gerenciador de Anúncios da Meta |
| 25/06/2026 | Treinamentos de e-mail marketing | Modelos, conteúdo em HTML, listas, assinaturas e métricas |
| 26/06/2026 | Encerramento/treinamento Marketing Pro | Contatos de marketing, revisão da base e agente de IA para WhatsApp em teste |
| 06/08/2026 | Treinamento HubSpot | Lead Scoring, atividade de Instagram e relatórios de anúncios |
| 11/08/2026 | Treinamento HubSpot | Relatórios de formulários, visualizações, envios e origem do tráfego |
| 23/09/2026 | Ajuda com e-mail marketing | Preparação, validação e início do envio da campanha “Condições especiais” |

As datas são as datas das reuniões. Uma demonstração ou treinamento não deve ser interpretado automaticamente como data de criação, publicação ou ativação definitiva do recurso.

## 12. Situação das atividades documentadas

| Atividade | Evidência disponível | Situação que pode ser afirmada |
|---|---|---|
| Listas e segmentação | Reuniões de 13/05 e 26/06/2026 | Listas, filtros e organização apresentados; inventário atual e higienização integral não comprovados |
| Listas de aniversariantes | Reunião de 13/05/2026 | Listas mensais demonstradas; envio automático de aniversário não comprovado |
| Reativação | Reunião de 13/05/2026 | Segmentos de 60, 90 e 120 dias demonstrados; funcionamento atual dos workflows a conferir |
| Contatos de marketing | Reunião de 26/06/2026 | Limite e utilização exibidos; números são históricos |
| Lead Scoring | Treinamento de 06/08/2026 | Critérios apresentados como configurados; resultado de conversão não comprovado |
| Modelos de WhatsApp | Treinamento de 03/06/2026 | Modelos utilitários preparados e submetidos; aprovação final a confirmar |
| Instagram e Meta Ads | Treinamentos de 03/06 e 06/08/2026 | Orientação, demonstração de métricas e acompanhamento; publicação de campanha específica não comprovada por esses registros |
| Campanhas de e-mail | Treinamentos de 25/06 e 23/09/2026 | Edição, seleção de público, revisão e consulta de métricas demonstradas |
| Campanha “Condições especiais” | Reunião de 23/09/2026 | Preparada e revisada; processo de envio iniciado; total entregue depende do relatório final |
| Agente de IA para WhatsApp | Reunião de 26/06/2026 | Em fase de testes; implantação final não comprovada |
| Indicadores de marketing | Reuniões de junho e agosto | Relatórios demonstrados; séries atuais e resultados consolidados a conferir |

As situações acima refletem as evidências consultadas. Não significam necessariamente que todas as pendências históricas permaneçam abertas atualmente.

## 13. Privacidade e cuidados com os dados

Como as atividades envolvem contatos e pacientes da clínica, a documentação pública deverá observar:
- não publicar nomes, telefones, endereços de e-mail ou identificadores de pacientes;
- não publicar informações clínicas, histórico de atendimento ou dados de procedimentos associados a pessoas identificáveis;
- não anexar listas de contatos ou exportações de marketing;
- utilizar números agregados somente quando relevantes e contextualizados por data;
- ocultar dados pessoais em capturas de campanhas, contatos e relatórios;
- respeitar preferências e assinaturas de comunicação;
- não presumir que o preenchimento de formulário autorize qualquer campanha promocional;
- não incluir credenciais, tokens, links administrativos ou informações de cobrança.

## 14. Evidências relacionadas

As evidências de marketing deverão ser organizadas em evidencias/02-marketing-hub-pro/, com subpastas próprias para:
- segmentação;
- campanhas e e-mails;
- Lead Scoring;
- WhatsApp e modelos;
- redes sociais e anúncios;
- indicadores e relatórios.

Registros de referência:
- **13/05/2026:** implementação HubSpot e apresentação das listas e segmentos.
- **03/06/2026:** “[Platform Consulting] Treinamento Redes Sociais”.
- **25/06/2026:** “[Platform Consulting] Treinamento email marketing”.
- **26/06/2026:** “[Encerramento do Projeto] Marketing Pro”.
- **06/08/2026:** “[Treinamento] Dra Luiza Lopes & Hal Company”.
- **11/08/2026:** treinamento de relatórios de formulários e marketing.
- **23/09/2026:** “[Email Marketing] Ajuda com email marketing”.

As gravações completas permanecem no armazenamento autorizado de Teams/SharePoint. O GitHub deverá conter apenas capturas aprovadas, anonimizadas e adequadas ao compartilhamento acadêmico.

## 15. Documentação técnica relacionada

| Arquivo | Conteúdo |
|---|---|
| solucoes/marketing-hub-pro/README.md | Visão geral da solução |
| segmentacao-de-contatos.md | Listas, filtros, segmentação e higienização da base |
| campanhas-de-email.md | Modelos, campanhas, envio e métricas de e-mail |
| lead-scoring.md | Pontuações Valor do Paciente e Conversão |
| automacoes.md | Workflows de comunicação e relacionamento |
| indicadores-de-marketing.md | Métricas e relatórios de marketing |

## 16. Síntese

As atividades de marketing digital do projeto envolveram organização e segmentação da base de contatos, preparação de modelos utilitários de WhatsApp, orientação sobre Instagram e Meta Ads, campanhas de e-mail marketing, demonstração de Lead Scoring e consulta de indicadores.

As reuniões de maio apresentaram listas de aniversariantes, reativação em períodos de 60, 90 e 120 dias e organização de segmentos por interesse e acompanhamento. Em junho, foram demonstradas a separação de contatos de marketing, a revisão de problemas da base importada, a preparação de modelos de WhatsApp e a orientação sobre redes sociais, anúncios e métricas de e-mail. Em agosto, foram apresentadas as pontuações Valor do Paciente e Conversão, além de relatórios de Instagram e anúncios. Em setembro, a campanha “Condições especiais” foi preparada, revisada e teve o envio iniciado durante a reunião, com recebimento de mensagem de teste e conferência do CTA para WhatsApp.

A documentação não transforma os quantitativos das reuniões em números atuais, nem atribui resultados de conversão, receita ou retorno sobre investimento sem os relatórios correspondentes. Também preserva como pendentes a confirmação da aprovação dos modelos da Meta, a revisão integral da base, o resultado final da campanha de setembro e a implantação do agente de IA para WhatsApp.