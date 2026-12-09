# 14 — Validação e Resultados

## 1. Objetivo

Este documento consolida as entregas, demonstrações, testes, validações e pendências identificados durante o projeto realizado para a Clínica Dra. Luiza Lopes.

A finalidade é apresentar os resultados que podem ser sustentados pelos registros disponíveis, distinguindo:
- entregas confirmadas;
- configurações e funcionalidades demonstradas;
- testes efetivamente realizados;
- avaliações e retornos da equipe da clínica;
- resultados quantitativos observados nas telas;
- inconsistências, limitações e pendências de validação.

O trabalho envolveu o HubSpot Content Starter para o site institucional, o Marketing Hub Pro para atividades de marketing e comunicação e o Sales Hub Starter para CRM, processos comerciais e controles operacionais e financeiros.

As evidências consideradas abrangem reuniões e treinamentos realizados entre maio e novembro de 2026. A confirmação posterior do responsável pelo projeto de que o novo site foi publicado e está no ar também é considerada para a classificação dessa entrega.

## 2. Critérios utilizados para validar os resultados

Para evitar que uma demonstração seja interpretada como implantação concluída, foram adotadas as seguintes classificações:

| Classificação | Critério |
|---|---|
| **Entrega confirmada** | O responsável confirmou que a entrega foi disponibilizada ou está em funcionamento |
| **Configurada/demonstrada** | A gravação mostra a configuração ou apresenta a funcionalidade como existente |
| **Testada** | Foi executado um exemplo de operação ou teste durante a reunião |
| **Treinada** | A equipe recebeu orientação ou praticou o procedimento |
| **Avaliada pela clínica** | Um integrante da clínica examinou a estrutura ou o procedimento e manifestou sua avaliação |
| **Validada parcialmente** | Parte do comportamento foi conferida, mas existem dados, filtros ou cenários adicionais a verificar |
| **Pendente de validação** | A reunião identificou ajuste, teste ou confirmação ainda necessário |
| **Não comprovada** | Os registros consultados não permitem afirmar que a atividade foi concluída ou que produziu determinado resultado |

Uma mesma frente pode apresentar mais de uma classificação. Por exemplo, uma funcionalidade pode ter sido configurada, demonstrada e testada em um cenário, mas ainda depender de validação operacional contínua.

## 3. Fontes e período de validação

Os principais registros utilizados são:

| Data | Registro | Tema relacionado à validação |
|---|---|---|
| 25/05/2026 | [Platform Consulting] Criação de procedimentos e fluxo de atendimento | Organização do CRM, etapas de atendimento e testes de mensagens de satisfação |
| 16/06/2026 | [Platform Consulting] Treinamento fluxo de atendimento | Teste do formulário do site, criação de contato, chatbot e caixa de entrada |
| 23/07/2026 | [Sync] Dra Luiza Lopes & Hal Company 23_07 | Conferência do painel Consultas, filtros e relatórios |
| 05 e 06/08/2026 | Treinamentos de CRM e atendimento | Classificação de contatos, propriedades, Lead Scoring e acompanhamento de pagamentos |
| 12/08/2026 | Treinamento e revisão financeira | Identificação de dados incompletos em Contas a Pagar e Contas a Receber |
| 13/08/2026 | Treinamento e revisão de estoque | Exercícios de movimentação e revisão de campos |
| 23/09/2026 | [Email Marketing] Ajuda com email marketing | Preparação, envio iniciado e teste de campanha |
| 29/09/2026 | [Treinamento] Controle de estoque 29_09 | Exercício de entrada, saída e conferência do saldo |
| 09/10/2026 | [Treinamento Receitas Médicas] Dra Luiza & Hal Company | Pipelines, workflows, recebimentos, relatórios e problema no link de avaliação |
| 29/10 e 05/11/2026 | Reuniões de revisão do site | Avaliação da estrutura e da navegação |
| 06/11/2026 | [Sync] Dra Luiza Lopes & HAL Company 06_11 | Treinamento de edição e apresentação de métricas do site e do blog |

As gravações mostram as condições existentes nas datas dos encontros. A demonstração em uma reunião não comprova automaticamente o estado atual da configuração.

## 4. Entrega do site institucional

O responsável pelo projeto confirmou posteriormente que o site institucional desenvolvido no HubSpot Content Starter foi publicado e está no ar.

As reuniões de 29/10/2026 e 05/11/2026 registram revisões da estrutura, navegação, páginas, catálogo de procedimentos, galeria, tecnologias, formulários, blog e visualização em dispositivos móveis. Em 05/11, a estrutura apresentada recebeu avaliação positiva da participante.

O treinamento de 06/11/2026 demonstra a orientação prática de uma integrante da equipe para editar páginas, textos, imagens, seções, botões, módulos, catálogo e blog.

**Classificação:** entrega confirmada pelo responsável; estrutura apresentada e avaliada pela clínica; treinamento prático documentado.

**Limites e informações a completar:**
- a URL pública do site está registrada no repositório: [www.draluizalopes.com](https://www.draluizalopes.com/);
- a data exata de publicação deve ser registrada;
- em 06/11/2026, o site antigo ainda estava no ar e a troca de DNS para o novo site estava pendente;
- a mesma reunião ainda mencionava a configuração final de meta description e uma checagem posterior;
- a publicação ocorreu depois daquela situação registrada, conforme confirmação posterior do responsável.

Por esse motivo, 06/11/2026 não deve ser apresentado como data comprovada da publicação do novo site.

## 5. Validações de formulários, chatbot e atendimento

### 5.1 Formulário do site e criação automática de contato

Na reunião de 16/06/2026, foi realizado um teste de preenchimento do formulário do site. A gravação mostra:
- preenchimento e envio de dados de teste;
- exibição dos dados enviados na área de formulários da caixa de entrada;
- apresentação de nome, telefone, e-mail e interesse/procedimento informado;
- criação automática do registro de contato no CRM;
- preenchimento automático da origem como Formulário e da fase/status inicial como Novo Contato;
- consulta do contato recém-criado na base de contatos.

A demonstração confirmou que, para o formulário testado, o contato era criado sem a necessidade de cadastrá-lo manualmente.

Foi explicado que o registro criado automaticamente ainda precisava ser assumido pelo responsável pelo atendimento e complementado com informações que não vinham no formulário.

**Classificação:** testada e demonstrada em 16/06/2026.

**Limite:** o teste comprova o comportamento do formulário utilizado naquela sessão. É necessário repetir o teste na versão pública atual do site para confirmar o comportamento dos formulários existentes após a publicação do novo site.

### 5.2 Notificações de envio do formulário

Durante o teste de 16/06/2026, a equipe conferiu o recebimento das notificações por e-mail. A mensagem não foi localizada imediatamente na caixa de entrada principal, mas foi encontrada na área de mensagens classificadas como “Outros” do serviço de e-mail.

A reunião também mostrou que o envio podia ser consultado diretamente na caixa de entrada do HubSpot, na seção Formulários, e pelo contato criado no CRM.

**Classificação:** localização e consulta dos registros demonstradas.

**Limite:** a gravação mostra a necessidade de orientar a equipe sobre a localização das notificações. Não comprova falha generalizada no envio de e-mails.

### 5.3 Chatbot do site

Na mesma reunião, foi realizado um exercício de interação com o chatbot. O teste demonstrou:
- apresentação de opções iniciais de atendimento;
- identificação de novo paciente ou paciente existente;
- seleção de tipo ou interesse de atendimento;
- coleta de nome, telefone e e-mail;
- finalização automática da conversa;
- registro da interação na caixa de entrada do HubSpot;
- criação do contato no CRM com origem Chatbot e dados coletados.

A gravação esclarece que, após finalizar, a conversa podia aparecer na seção de conversas fechadas, e não na lista de conversas abertas. O histórico da interação permanecia consultável.

**Classificação:** demonstrada e testada durante o treinamento.

**Limite importante:** o chatbot coletava a solicitação e encaminhava informações, mas não concluía automaticamente o agendamento de uma consulta. A equipe precisava continuar o contato e cadastrar a consulta manualmente.

### 5.4 Página de avaliação com direcionamento ao WhatsApp

A reunião de 16/06/2026 também distinguiu o formulário do site de uma página de avaliação que direcionava o interessado ao WhatsApp.

Nessa página, a pessoa preenchia os dados e era encaminhada para conversar com a equipe pelo WhatsApp. A gravação esclarece que essa página não correspondia ao mesmo formulário do site que criava o contato automaticamente no teste anterior.

**Classificação:** comportamento demonstrado.

**Limite:** não se deve afirmar que toda página que exibia campos de preenchimento gerava um registro de formulário no HubSpot. O destino dependia do tipo de página e da configuração apresentada.

### 5.5 Ficha estética e termo de uso de imagem

Na reunião de 16/06/2026, também foram demonstrados formulários relacionados à ficha estética e ao termo de uso de imagem.

A ficha estética preenchida pelo paciente no iPad era apresentada como origem de informações que alimentavam o contato e a área de histórico/avaliação. O termo de uso de imagem atualizava a informação de autorização e a respectiva data no contato já existente.

A gravação diferencia os comportamentos:
- a ficha estética podia criar e preencher informações do contato;
- o termo de uso de imagem atualizava a autorização no registro existente, sem criar outro contato.

**Classificação:** fluxo demonstrado.

**Limite:** este documento não reproduz dados clínicos, respostas de pacientes ou conteúdo de formulários individuais.

## 6. Fluxos de consulta, procedimento e pesquisa de satisfação

### 6.1 Atualização do status da consulta

Na reunião de 25/05/2026, foi apresentada a organização das etapas de atendimento e o relacionamento entre o procedimento e o status da consulta.

A lógica demonstrada incluía:
- registro manual do agendamento;
- mudança automática para Confirmado quando o paciente utilizasse a ação de confirmação prevista na mensagem;
- atualização manual nos casos em que a confirmação chegasse por outro canal;
- registro manual de reagendamento, cancelamento e falta, conforme a situação;
- atualização automática para Realizado quando o procedimento fosse finalizado pelo processo previsto.

O treinamento também destacou que campos como data de retorno e data da última consulta poderiam ser preenchidos automaticamente conforme os registros e os workflows demonstrados.

**Classificação:** estrutura e comportamento demonstrados e treinados.

**Limite:** a equipe ainda precisava executar manualmente etapas relevantes, como agendamento, reagendamento, cancelamento, falta e confirmação recebida fora do botão. Portanto, o processo não era totalmente automático.

### 6.2 Teste de mensagens de satisfação e pós-consulta

Na reunião de 25/05/2026, foi explicado que contatos de teste haviam recebido mensagens de pesquisa de satisfação durante os testes do fluxo. A equipe confirmou que duas pessoas utilizadas nos testes haviam recebido mensagens.

A demonstração apresentou o relacionamento entre o fechamento do procedimento, a atualização do status da consulta e os disparos posteriores de mensagens.

**Classificação:** teste de mensagens realizado em cenário de validação.

**Limite:** os registros de teste não representam taxa de resposta ou de satisfação dos pacientes. Também não comprovam que todos os cenários de atendimento tenham sido executados sem falhas.

### 6.3 Retorno da clínica sobre a organização do atendimento

Na reunião de 25/05/2026, após a apresentação das alterações no fluxo, a Dra. Luiza afirmou que a organização havia melhorado e que o passo a passo estava mais claro. Em outros encontros, a equipe também manifestou avaliação positiva de alterações nas telas e nos processos.

Essas manifestações são registros qualitativos de avaliação da estrutura apresentada.

**Limite:** comentários positivos em reunião não constituem medição quantitativa de produtividade, redução de tempo ou redução de erros.

### 6.4 Problema identificado no link de avaliação

Na reunião de 09/10/2026, a equipe relatou que pacientes estavam encontrando um erro ao clicar no link de avaliação em dispositivos móveis.

Durante a conferência, foi identificada uma divergência de grafia no endereço: o modelo utilizava uma variação no plural, enquanto o endereço esperado estava no singular. O responsável informou que faria a correção no modelo.

**Classificação:** problema identificado e correção proposta durante a reunião.

**Pendência:** não foi localizado, entre os registros consultados, um teste posterior que comprove o funcionamento do link corrigido em dispositivos móveis. A validação final precisa ser realizada.

## 7. Resultados relacionados ao CRM e aos processos comerciais

### 7.1 Classificação e organização de contatos

Os treinamentos de 25/05, 05/08 e 06/08/2026 apresentaram propriedades e critérios para organizar os contatos, incluindo:
- origem do contato;
- tipo de relacionamento, como lead, paciente, fornecedor e parceiro;
- fase do ciclo de vida;
- status do lead;
- interesse em procedimento;
- profissional responsável pelo agendamento;
- profissional responsável pela execução do procedimento;
- preferências e assinaturas de comunicação.

A equipe recebeu orientação para classificar e atualizar os registros de acordo com a etapa de atendimento.

**Classificação:** propriedades e critérios demonstrados e treinados.

**Limite:** os registros consultados não apresentam auditoria completa da base para confirmar que todos os contatos estavam classificados corretamente ao final do projeto.

### 7.2 Pontuação de leads e classificação de pacientes

Na reunião de 06/08/2026, foi demonstrada a funcionalidade Lead Scoring, com critérios identificados como “Valor do Paciente” e “Conversão”.

A demonstração apresentou regras de pontuação relacionadas a procedimentos realizados, valores e informações de conversão, incluindo pontuações positivas e penalizações para determinadas situações.

Também foi explicada a diferença entre a pontuação Lead Scoring e uma classificação de relacionamento/fidelidade de pacientes.

**Classificação:** funcionalidade e critérios apresentados como configurados no ambiente naquela reunião.

**Limite:** não há medição de precisão da pontuação, comparação de conversão antes/depois ou evidência que permita atribuir melhoria comercial ao Lead Scoring.

### 7.3 Pipelines de negócios

Na reunião de 09/10/2026 foram apresentados quatro pipelines principais:
1. Procedimentos;
2. Protocolos;
3. Contas a Pagar;
4. Contas a Receber.

Também foram demonstrados rótulos e associações para identificar o tipo de registro relacionado ao paciente.

**Classificação:** estruturas apresentadas e explicadas à equipe.

**Limite:** a apresentação dos pipelines não comprova que todos os registros históricos tenham sido migrados ou revisados nem que todos os fluxos estivessem sendo utilizados de forma contínua.

### 7.4 Processos de estoque no CRM

As reuniões de agosto, setembro e outubro demonstraram dois pipelines adicionais para organizar movimentações de estoque: Entrada e Saída.

Na reunião de 09/10/2026, foi explicado que as movimentações passavam por uma etapa de registro e outra de conclusão/baixa.

**Classificação:** estruturas demonstradas e treinamento realizado.

**Limite:** a integridade do inventário registrado precisa ser comparada com a contagem física e os controles operacionais da clínica.

## 8. Resultados das atividades de marketing digital

### 8.1 Campanha de e-mail “Condições especiais”

Na reunião de 23/09/2026, foi preparada a campanha promocional “Condições especiais” no HubSpot Marketing Hub Pro.

A gravação registra:
- edição do modelo de e-mail;
- substituição e posicionamento de imagens;
- ajustes no logotipo, cores e identidade visual;
- organização dos textos e chamadas para ação;
- configuração de assunto e texto de pré-visualização;
- identificação do remetente;
- seleção da lista de contatos;
- conferência dos links e redes sociais;
- visualização da mensagem em formato de cliente de e-mail;
- associação da campanha ao calendário de campanhas;
- início do processamento/envio;
- recebimento de uma mensagem durante a reunião;
- teste do botão com direcionamento para WhatsApp.

A lista selecionada apresentava 1.610 contatos de e-mail marketing. Durante a reunião, o sistema mostrou o início do processamento e uma mensagem de teste foi recebida. Ao clicar no botão, o direcionamento para o WhatsApp foi demonstrado.

**Classificação:** campanha preparada, revisada e envio iniciado; recebimento e botão testados durante a reunião.

**Limite:** a gravação não permite afirmar que os 1.610 contatos tenham recebido a mensagem. O quantitativo efetivo de entregues, rejeitados, aberturas e cliques deve ser consultado no relatório individual da campanha.

### 8.2 Redes sociais e anúncios

O treinamento de 03/06/2026 orientou a equipe sobre impulsionamento no Instagram e criação de campanhas pelo Gerenciador de Anúncios da Meta. Foram demonstrados objetivos, públicos, localização, orçamento, formatos e chamadas para ação.

Em reuniões posteriores, foram apresentados relatórios de redes sociais e anúncios conectados ao HubSpot, com métricas de investimento, impressões, alcance, cliques e interações, conforme a disponibilidade das contas conectadas.

**Classificação:** orientação, demonstração de recursos e apresentação de relatórios.

**Limite:** os registros não comprovam que uma nova campanha paga tenha sido publicada durante o treinamento de 03/06 nem permitem atribuir determinado número de leads, vendas ou receita à capacitação.

### 8.3 Métricas de marketing e relatórios

Em reuniões de agosto e outubro, foram apresentados relatórios de redes sociais, anúncios, formulários e campanhas. Na reunião de 09/10/2026, foi explicado que relatórios de Anúncios, Sites e Redes Sociais eram destinados à integrante responsável pelo marketing.

**Classificação:** relatórios demonstrados e orientação de acesso.

**Limite:** os valores mostrados nas telas são históricos e dependem do período, das contas conectadas e dos filtros. Não devem ser apresentados como resultados atuais ou como impacto comprovado do projeto.

## 9. Resultados do controle de estoque

### 9.1 Exercício de movimentação

O treinamento de 29/09/2026 incluiu demonstração e prática de entrada e saída de produtos e consulta ao painel de estoque.

No exemplo registrado:
- foi lançada uma entrada de 20 unidades;
- foi lançada uma saída de 10 unidades;
- o painel apresentou saldo acumulado de 10 unidades.

Também foram demonstrados campos para nome do produto, SKU, apresentação, quantidade, unidade/filial, lote, validade, fornecedor, documento, local de armazenamento, motivo da movimentação e estoque mínimo.

**Classificação:** procedimento demonstrado, exercício prático realizado e cálculo do saldo conferido no exemplo.

**Limite:** o saldo de 10 unidades é um exemplo de treinamento, não o inventário real da clínica. O exercício não equivale a uma contagem física ou conciliação completa dos produtos existentes.

### 9.2 Relatórios de estoque

Foram demonstrados relatórios de saldo acumulado por produto, entradas e saídas por período, consumo, controle de validade, custos e auditoria de movimentações.

A equipe também foi orientada a não digitar o saldo diretamente, pois ele deveria resultar das entradas e saídas registradas.

**Classificação:** relatórios e regras operacionais demonstrados.

**Pendência:** conferir se os registros reais, lotes, validades, fornecedores e saldos estão completos e consistentes com o estoque físico.

## 10. Resultados dos processos financeiros

### 10.1 Contas a Pagar e Contas a Receber

As reuniões de agosto e outubro apresentaram os pipelines financeiros, registros de parcelas, visualizações e painéis de Contas a Pagar e Contas a Receber.

Foram demonstradas consultas de valores previstos, recebidos, vencidos, despesas pagas e despesas em aberto, além de relatórios por mês, categoria, forma de pagamento e conta de destino.

**Classificação:** estruturas, visualizações e relatórios demonstrados.

### 10.2 Qualidade dos registros e inconsistências identificadas

Na reunião de 12/08/2026, foi identificado que alguns registros de Contas a Pagar não tinham o valor total preenchido na propriedade correta ou não estavam associados ao fornecedor. Essas ausências afetavam os valores apresentados nos relatórios.

Na reunião de 09/10/2026, foi observada uma visualização financeira que não apresentava o total esperado. O responsável informou que faria conferência adicional.

Essas ocorrências demonstram que a qualidade dos indicadores dependia do preenchimento correto dos campos e da conferência dos registros de origem.

**Classificação:** inconsistências identificadas e orientações de correção apresentadas.

**Pendência:** confirmar se os registros históricos foram corrigidos e se os relatórios passaram a refletir os dados completos.

### 10.3 Baixa automática de parcelas já cadastradas

Nos treinamentos de agosto, foi demonstrado um workflow relacionado às parcelas já cadastradas no Contas a Receber. No cenário de cartão de crédito, a automação apresentada utilizava a data prevista de recebimento para atualizar a parcela para Recebido, copiar o valor da parcela para o campo de valor recebido e preencher a data de fechamento/recebimento.

Na reunião de 09/10/2026, também foram apresentados workflows separados para marcar faturas vencidas no Contas a Pagar e liquidar pagamentos de vendas no Contas a Receber. Durante a conferência, foram consultados registros e datas de recebimentos, e o responsável afirmou que o fluxo de liquidação estava funcionando, embora uma visualização de relatório ainda precisasse de ajuste.

**Classificação:** baixa/liquidação de recebimentos demonstrada; registros e datas consultados em reunião.

**Limite:** a gravação não comprova que a automação se aplique a toda forma de pagamento ou a todos os cenários de recebimento. A configuração e o histórico de execução atuais devem ser conferidos.

### 10.4 Criação automática de todas as parcelas

A criação automática dos negócios correspondentes a todas as parcelas foi solicitada pela clínica para reduzir o cadastro individual.

Na reunião de 09/10/2026, foram discutidos critérios como forma de pagamento, condição parcelada, quantidade de parcelas e valor da parcela. O responsável explicou que a licença apresentava limitações para parcelamentos maiores, especialmente cenários de oito ou dez parcelas, e informou que faria novos testes.

**Classificação:** solicitação discutida e alternativa técnica em avaliação.

**Resultado comprovado:** a criação automática de todas as parcelas não foi comprovada como concluída. O cadastro individual continuava sendo a rotina explicada à equipe.

É importante não confundir:
- a **baixa/liquidação automática** de uma parcela que já foi cadastrada;
- a **criação automática** de todos os negócios de parcelas a partir de um procedimento ou protocolo parcelado.

São processos diferentes, e apenas o primeiro foi demonstrado como funcional nos registros consultados.

## 11. Resultados dos relatórios e indicadores

O responsável pelo projeto informou a existência de **13 painéis** no ambiente de acompanhamento. As reuniões demonstraram painéis e grupos de relatórios de consultas, visão geral/executiva, comercial, clientes e atendimento, marketing, redes sociais, anúncios, Contas a Pagar, Contas a Receber, Visão Financeira, estoque, satisfação e análise do site.

Na reunião de 23/07/2026, foi demonstrado o painel Consultas e discutida a necessidade de filtros mensais para a reunião da equipe. Um relatório que deveria contabilizar um protocolo como realizado não o apresentava; foi identificada uma divergência de filtro e o responsável informou que faria o ajuste.

Na mesma reunião, foi conferida a quantidade de registros realizados diretamente no CRM em relação ao relatório. A conferência mostrou a importância de aplicar o mesmo período e os mesmos critérios nas duas consultas.

Na reunião de 09/10/2026, foi apresentada uma tela de pesquisa de satisfação com 140 respostas classificadas como Excelente desde a configuração do sistema. Esse número corresponde à tela consultada naquela data, não à satisfação atual de todos os pacientes.

**Classificação:** painéis e grupos de relatórios demonstrados; alguns filtros e dados foram revisados.

**Limites:**
- as transcrições não apresentam uma lista única e completa dos 13 painéis com nomes exatos, relatórios e filtros;
- alguns relatórios foram apresentados como em ajuste ou precisando de correção;
- o número 140 é um dado histórico da tela em 09/10/2026;
- o inventário individual dos 13 painéis ainda precisa ser conferido diretamente no ambiente.

## 12. Resultados do desenvolvimento e capacitação do site

As reuniões de 29/10/2026 e 05/11/2026 registram revisão da navegação, catálogo de procedimentos, galeria, página de tecnologias, blog, formulários e visualização móvel.

Na reunião de 05/11/2026, a estrutura apresentada recebeu avaliação positiva da participante. Em 06/11/2026, uma integrante da equipe praticou a edição de imagens, textos, seções e páginas no Content Starter.

Durante o treinamento de 06/11, foram apresentados relatórios de tráfego e desempenho do site e do blog. Na tela consultada, foram mencionados 179 acessos e duas visitas atribuídas a uma origem de IA.

**Classificação:** estrutura apresentada e avaliada; treinamento prático realizado; métricas da ferramenta demonstradas.

**Limite importante:** na própria reunião de 06/11, o site antigo ainda estava no ar e a mudança de DNS para o novo site permanecia pendente. Assim, os 179 acessos e as demais métricas daquela tela não podem ser atribuídos automaticamente ao novo site institucional publicado posteriormente.

A aprovação da estrutura visual também não representa validação clínica de todos os textos, nomes de tecnologias, procedimentos ou imagens, nem uma auditoria completa de acessibilidade, SEO, responsividade ou funcionamento de todos os formulários.

## 13. Resultados quantitativos que podem ser citados com contexto

Os números abaixo aparecem nas telas ou nos exercícios das reuniões. São referências históricas e devem manter a data e o contexto de origem.

| Número observado | Data e contexto | Interpretação permitida |
|---|---|---|
| 1.610 contatos | 23/09/2026 — tamanho da lista selecionada para a campanha de e-mail | Quantidade de registros na lista selecionada; não é o número comprovado de entregas |
| 179 acessos | 06/11/2026 — área de análise do site consultada antes da troca de DNS | Métrica da propriedade/tela visualizada naquela data; não atribuir automaticamente ao novo site |
| 2 visitas atribuídas à origem de IA | 06/11/2026 — mesma área de análise do site | Valor histórico da tela, dependente da classificação de origem |
| 140 avaliações Excelente | 09/10/2026 — relatório de pesquisa de satisfação | Total mostrado na visualização desde a configuração; não representa avaliação atual de todos os pacientes |
| 20 entradas e 10 saídas, saldo 10 | 29/09/2026 — exercício prático de estoque | Demonstração do cálculo do saldo; não representa inventário físico |
| 13 painéis | Quantidade informada pelo responsável pelo projeto | Quantidade a conferir individualmente na plataforma |

Os números não devem ser somados, comparados ou apresentados como indicadores de impacto sem considerar período, filtro, origem e tipo de registro.

## 14. Quadro consolidado de entregas e validações

| Frente | Resultado comprovado | Classificação | Ponto ainda necessário |
|---|---|---|---|
| Site institucional | Site desenvolvido no Content Starter e publicação confirmada pelo responsável | Entrega confirmada | Registrar URL pública e data de publicação |
| Estrutura e navegação do site | Revisão e avaliação positiva em reuniões | Demonstrada/avaliada | Conferir versão pública e conteúdos finais |
| Edição do site | Prática acompanhada com integrante da equipe | Treinada | Confirmar autonomia e ajustes posteriores |
| Formulário do site | Envio de teste gerou contato no CRM com dados básicos | Testada | Repetir teste na versão pública atual |
| Chatbot | Teste coletou dados, finalizou interação e registrou contato | Testado | Validar comportamento atual e encaminhamentos |
| Agendamento pelo chatbot | A gravação esclarece que o agendamento não era feito automaticamente | Não automatizado no cenário demonstrado | Confirmar fluxo atual de continuidade pelo WhatsApp |
| Página de avaliação | Direcionamento ao WhatsApp demonstrado | Demonstrada | Testar a página pública atual |
| Ficha estética | Preenchimento e atualização do contato demonstrados | Demonstrada | Conferir formulários e integrações atuais |
| Termo de uso de imagem | Atualização de autorização em contato existente demonstrada | Demonstrada | Validar o comportamento atual |
| Fluxo de consulta e satisfação | Atualização de status e mensagens testadas em cenário de treinamento | Testada parcialmente | Testar todos os cenários e links atuais |
| Pesquisa de satisfação | Relatório apresentado; 140 respostas Excelente na tela de 09/10 | Demonstrada | Confirmar link, envios e funcionamento em celular |
| Campanha de e-mail | Campanha preparada, envio iniciado e link de WhatsApp testado | Executada em sessão | Consultar entregas, rejeições, aberturas e cliques |
| Redes sociais e anúncios | Treinamento sobre Instagram e Meta Ads; relatórios apresentados | Treinada/demonstrada | Verificar campanhas publicadas e seus resultados |
| Lead Scoring | Critérios Valor do Paciente e Conversão demonstrados | Demonstrada | Validar configuração atual e resultados |
| CRM e classificação de contatos | Propriedades e critérios explicados à equipe | Treinada/demonstrada | Auditar consistência da base |
| Pipelines comerciais | Procedimentos, Protocolos, Contas a Pagar e Contas a Receber apresentados | Demonstrados | Confirmar uso e operação de cada fluxo |
| Controle de estoque | Entrada/saída e saldo conferidos em exercício | Testada em treinamento | Conciliar registros com inventário físico |
| Contas a Pagar/Receber | Pipelines e painéis apresentados; inconsistências identificadas | Demonstrados parcialmente | Corrigir e conferir dados de origem e relatórios |
| Baixa/liquidação automática | Workflows de recebimento e vencimento apresentados; exemplos consultados | Demonstrada | Conferir configuração e histórico de execução atuais |
| Criação automática de parcelas | Solicitação discutida, com limitações de licença | Pendente de validação | Confirmar se houve implementação posterior |
| Painéis e indicadores | Vários grupos de relatórios apresentados | Demonstrados parcialmente | Confirmar a lista e o conteúdo dos 13 painéis |

## 15. Limitações e riscos para a interpretação dos resultados

Os registros permitem descrever atividades realizadas e exemplos testados, mas não sustentam todas as conclusões sobre impacto operacional.

Devem ser observados os seguintes limites:

1. **Ausência de linha de base comparativa:** não há, nos registros consultados, uma série de dados antes e depois que permita quantificar a evolução da clínica.
2. **Resultados de marketing incompletos:** a preparação e o início do envio de uma campanha não permitem afirmar taxa de entrega, abertura, clique ou conversão sem o relatório correspondente.
3. **Dados financeiros dependentes do preenchimento:** campos incompletos e vínculos ausentes afetaram os relatórios apresentados.
4. **Filtros de relatórios sujeitos a ajustes:** divergências foram identificadas durante a revisão de consultas e indicadores.
5. **Automações com pendências:** o agente de IA para WhatsApp e a criação automática de parcelas foram apresentados em fase de teste ou com necessidade de ajustes.
6. **Agendamento não inteiramente automático:** a demonstração do chatbot mostrou coleta e registro de solicitações, mas a consulta era agendada manualmente pela equipe.
7. **Treinamento não equivale a adoção:** a prática durante uma reunião não comprova utilização contínua e autônoma pela equipe.
8. **Indicadores sem inventário final:** a quantidade de 13 painéis foi informada pelo responsável, mas sua conferência individual ainda é necessária.
9. **Métricas do site sem identificação definitiva da propriedade:** os dados de 06/11 foram consultados antes da troca de DNS para o novo site.

Por esses motivos, não se afirmam aumentos de receita, conversão, produtividade, redução de custos ou melhoria de satisfação sem dados comparáveis e evidências de validação.

## 16. Pendências de validação e próximos controles

Antes da conclusão final do relatório acadêmico, recomenda-se conferir:

| Pendência | Verificação necessária | Evidência esperada |
|---|---|---|
| Publicação do site | Registrar endereço público e data efetiva | URL pública e captura do site no ar |
| Formulários | Submeter formulário de teste na versão publicada | Registro de envio e contato criado |
| Chatbot e WhatsApp | Testar opções, registro e encaminhamento para equipe | Capturas anonimizadas e histórico de teste |
| Página de avaliação | Verificar direcionamento ao WhatsApp | Captura da página e teste do botão |
| Ficha estética e termo de imagem | Testar atualização de contato e autorização | Registro de teste anonimizado |
| Pesquisa de satisfação | Testar envio e abertura do link em celular | Registro de envio e link funcional |
| Campanha de e-mail | Consultar o relatório da campanha de 23/09/2026 | Entregues, rejeições, aberturas e cliques |
| Lead Scoring | Conferir critérios e pontuações atuais | Captura da configuração e exemplo de teste |
| Pipelines comerciais | Conferir etapas e registros em uso | Capturas das etapas e registros anonimizados |
| Baixa de recebimentos | Conferir workflows e histórico de execução | Configuração atual e amostra de execução |
| Parcelamentos | Verificar se a criação automática foi concluída ou mantida manual | Workflow e histórico de execução |
| Controle de estoque | Comparar saldo registrado com inventário físico | Relatório e conferência do responsável |
| Financeiro | Corrigir campos e conferir relatórios com registros de origem | Relatórios e amostra anonimizada |
| Pesquisa de satisfação | Confirmar se o link corrigido funciona | Teste em dispositivo móvel |
| 13 painéis | Conferir nome, relatórios, métricas e filtros de cada painel | 13 fichas e capturas autorizadas |

A situação atual de cada item deve ser atualizada somente depois da verificação correspondente.

## 17. Cronologia dos principais marcos de validação

| Data | Marco | Resultado ou observação |
|---|---|---|
| 25/05/2026 | Revisão dos procedimentos e fluxo de atendimento | Ajustes apresentados, avaliação positiva da organização e testes de mensagens de satisfação |
| 16/06/2026 | Testes de formulário e chatbot | Formulário criou contato no CRM; chatbot coletou dados e registrou interação; agendamento continuava manual |
| 23/07/2026 | Revisão de relatórios de consultas | Painel Consultas demonstrado; filtros mensais ajustados; divergência em relatório identificada |
| 05 e 06/08/2026 | Treinamentos e revisões de CRM | Classificação de contatos, propriedades, Lead Scoring e processos de pagamento apresentados |
| 12/08/2026 | Revisão de relatórios financeiros | Campos incompletos identificados e painéis financeiros apresentados |
| 13/08/2026 | Continuidade da configuração de estoque | Movimentações e relatórios demonstrados; visualizações ajustadas |
| 23/09/2026 | Campanha de e-mail | Campanha preparada, envio iniciado, recebimento de teste e botão de WhatsApp conferidos |
| 29/09/2026 | Treinamento de estoque | Entrada e saída praticadas; saldo de exemplo conferido no painel |
| 09/10/2026 | Revisão de pipelines e workflows | Estruturas e automações apresentadas; criação de parcelas e link de avaliação com pendências |
| 29/10/2026 | Revisão do site | Ajustes de navegação e conteúdo apresentados |
| 05/11/2026 | Apresentação do site | Estrutura avaliada e visualização móvel conferida |
| 06/11/2026 | Treinamento de edição do site | Prática de edição; DNS e SEO ainda mencionados como etapas finais naquela reunião |
| Data posterior não especificada | Publicação do site | Confirmada pelo responsável pelo projeto; data exata a registrar |

## 18. Tratamento dos marcos de encerramento

Há mensagens de encerramento enviadas em 13/05/2026 e 09/10/2026 que mencionam a conclusão do projeto após treinamento e solicitam avaliações relacionadas à HubSpot.

Ao mesmo tempo, existem registros de atividades, revisões e treinamentos em agosto, setembro, outubro e novembro. A continuidade dessas atividades deve ser apresentada conforme suas datas e seus conteúdos, sem presumir que as mensagens de encerramento representem a conclusão definitiva de todas as entregas descritas neste repositório.

É importante distinguir o encerramento administrativo solicitado pela HubSpot, associado às pesquisas de avaliação, dos registros posteriores de revisão, capacitação e desenvolvimento do site. A documentação acadêmica deve explicar essa cronologia com base nos registros, sem criar uma segunda fase ou um novo contrato que não esteja comprovado.

## 19. Privacidade e integridade das evidências

Os resultados e capturas publicados neste repositório não devem revelar:
- nomes, telefones, e-mails ou identificadores de pacientes;
- informações clínicas, receitas ou histórico de procedimentos;
- valores individualizados, parcelas ou dados bancários;
- informações confidenciais de fornecedores;
- credenciais, tokens, links administrativos ou dados de acesso.

Sempre que possível, devem ser utilizados registros de teste, dados agregados e capturas anonimizadas. As gravações completas permanecem no ambiente autorizado de Teams/SharePoint.

## 20. Síntese dos resultados

Os registros mostram que o projeto envolveu o desenvolvimento e a publicação do site institucional, a apresentação e utilização de recursos de marketing e CRM, a organização de pipelines, o treinamento de processos de estoque e financeiros e a apresentação de relatórios e indicadores.

Entre as validações práticas documentadas estão o teste de formulário com criação automática de contato, o teste do chatbot com registro de solicitação, os testes de mensagens de satisfação, a preparação e o início do envio de uma campanha de e-mail e o exercício de entrada e saída de estoque com conferência de saldo no painel.

Também foram identificados limites importantes: o chatbot não concluía o agendamento de consultas; os formulários e as páginas que direcionavam ao WhatsApp tinham comportamentos diferentes; os dados financeiros e filtros de relatórios exigiam conferência; o link de avaliação apresentava erro; e a criação automática de todas as parcelas permanecia sujeita a testes e limitações de licença.

A baixa automática de parcelas já cadastradas e os workflows de vencimento e liquidação foram demonstrados como recursos existentes, mas sua operação atual deve ser confirmada no ambiente.

O resultado mais claramente confirmado como entrega publicada é o site institucional. Para as demais frentes, os resultados são apresentados conforme sua classificação — demonstrados, testados, treinados, avaliados ou pendentes — sem atribuir ganhos de receita, conversão, produtividade ou satisfação que não estejam sustentados por dados comparativos.

## 21. Vídeo de evidência do projeto

O vídeo de evidência disponibilizado para a documentação do projeto está hospedado no OneDrive e pode ser acessado pelo link externo: [Assistir ao vídeo de evidência do projeto](https://1drv.ms/v/c/fb652a2cbdd8c22a/IQCO-pSkdXgRTIQLKwWA6RoyAXHAy2yUtyrKQdIexRN7lFI?e=uA3Cs8). O arquivo não está anexado ao GitHub; sua visualização depende das permissões de compartilhamento configuradas no OneDrive.
