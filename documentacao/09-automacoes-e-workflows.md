# 09 — Automações e Workflows

## 1. Objetivo

Este documento consolida as automações e os workflows identificados nas reuniões e nos treinamentos do projeto da Clínica Dra. Luiza Lopes.

O inventário abrange processos de:
- criação e classificação inicial de contatos;
- lembretes, confirmação, reagendamento e falta em consultas;
- atualização de registros após procedimentos;
- pesquisa de satisfação e mensagens de pós-consulta;
- acompanhamento e reativação de pacientes;
- conclusão de protocolos;
- classificação, pontuação e resumo de interações;
- atualização de contas a pagar e contas a receber;
- acompanhamento de parcelas já cadastradas.

O documento também identifica solicitações e recursos que não foram comprovados como implantados, como o envio automático de aniversário, a criação de um negócio para cada consulta e a criação de uma tarefa padrão para todo novo lead.

A descrição é consolidada a partir dos registros de 13/05/2026, 25/05/2026, 26/06/2026, 28/07/2026, 05/08/2026, 06/08/2026, 12/08/2026 e 09/10/2026, além das documentações técnicas específicas de Marketing Hub Pro e Sales Hub Starter.

## 2. Critérios de documentação

As reuniões e as transcrições foram utilizadas para distinguir os diferentes níveis de comprovação:

| Classificação | Significado neste documento |
|---|---|
| Demonstrada | A funcionalidade ou o comportamento foi apresentado em tela ou explicado durante reunião |
| Testada | Foi realizado um teste ou exemplo prático durante a reunião |
| Configurada, conforme a demonstração | A reunião apresentou o fluxo como existente ou configurado naquela data |
| Ação manual | A equipe precisava alterar uma propriedade, criar um registro ou confirmar uma informação |
| Em teste ou pendente | A reunião registrou limitação, erro ou necessidade de validação posterior |
| Não comprovada | As fontes consultadas não permitem afirmar que a funcionalidade foi implantada ou que permanece ativa |

A data da reunião não corresponde automaticamente à data de criação do workflow. Quando a gravação demonstra uma automação já existente, o documento registra a demonstração sem presumir quem a criou ou quando foi configurada.

Também não se presume que workflows apresentados em uma reunião continuem ativos, sem erros ou com a mesma configuração atualmente.

## 3. Organização das automações por solução

As três soluções HubSpot foram utilizadas com finalidades diferentes, mas alguns processos conectam informações de mais de uma frente.

| Frente | Responsabilidade documentada | Exemplos relacionados |
|---|---|---|
| Content Starter | Site e mecanismos de captação | Formulário do site, landing page e chamadas para contato |
| Marketing Hub Pro | Marketing, segmentação e comunicação | Listas, campanhas, modelos de WhatsApp, mensagens e acompanhamento de relacionamento |
| Sales Hub Starter | CRM e processos comerciais | Contatos, propriedades, consultas, negócios, procedimentos, protocolos e processos financeiros |

Nem todo workflow apresentado no ambiente foi identificado com segurança como exclusivo de uma licença. Por isso, este inventário descreve o comportamento no nível do ambiente HubSpot quando a gravação não indica claramente o produto responsável.

Os detalhes das automações de marketing e das automações de CRM estão nos seguintes arquivos:
- solucoes/marketing-hub-pro/automacoes.md;
- solucoes/sales-hub-starter/automacoes.md.

## 4. Criação e classificação inicial de contatos

### 4.1 Entrada por formulário e chatbot

Nas reuniões de 16/06/2026 e 25/05/2026, foi demonstrado que o envio do formulário do site ou a entrada pelo chatbot podia criar um contato no CRM.

O comportamento apresentado incluía:
- criação do registro de contato;
- preenchimento da origem correspondente ao canal, como Formulário ou Chatbot;
- classificação inicial da fase do ciclo de vida como Novo contato.

A equipe ainda precisava:
- conferir os dados cadastrais;
- identificar se a pessoa já era paciente;
- atribuir o proprietário do contato;
- complementar informações de qualificação;
- atualizar tipo de contato, ciclo de vida e status comercial conforme o atendimento avançasse.

### 4.2 Limite relacionado ao site publicado

O teste de formulário realizado em junho de 2026 comprova o comportamento do formulário utilizado naquela sessão. Como o novo site foi publicado posteriormente, a integração dos formulários da versão pública atual precisa ser validada separadamente.

O chatbot demonstrado também não realizava o agendamento automático da consulta. A equipe precisava dar continuidade ao atendimento e combinar a data e o horário.

**Situação documentada:** criação e classificação inicial por formulário e chatbot foram demonstradas e testadas em junho de 2026; funcionamento dos formulários atuais do site publicado precisa de novo teste.

## 5. Lembrete automático de consulta

### 5.1 Condições de inscrição apresentadas

No treinamento de 12/08/2026, foi explicado que o workflow de lembrete dependia do preenchimento correto dos dados da consulta.

As condições mencionadas incluíam:
- status da consulta como Agendado;
- data e horário da consulta preenchidos;
- profissional responsável informado;
- número de WhatsApp disponível no contato.

A ausência de qualquer uma dessas informações poderia impedir o envio do lembrete.

### 5.2 Ação automática

O comportamento demonstrado era enviar uma mensagem de WhatsApp um dia antes da consulta.

A mensagem utilizava dados para personalização, como nome do paciente, data e horário da consulta e profissional responsável.

### 5.3 Responsabilidade manual

A equipe permanecia responsável por cadastrar e conferir:
- data;
- horário;
- profissional;
- tipo de consulta;
- status Agendado;
- número de WhatsApp.

O workflow não substituía a criação correta do agendamento.

**Situação documentada:** fluxo apresentado e testado em treinamento; gatilho, modelo e funcionamento atuais devem ser conferidos no HubSpot.

## 6. Confirmação da consulta

A confirmação automática foi demonstrada nos treinamentos de maio, agosto e outubro.

O fluxo apresentado funcionava da seguinte maneira:

1. a equipe registrava a consulta como Agendado;
2. o paciente recebia o lembrete;
3. a mensagem apresentava o botão Confirmar consulta;
4. quando o paciente clicava no botão, o HubSpot atualizava o status para Confirmado.

Quando o paciente respondia apenas por texto, sem utilizar o botão, o status não era necessariamente atualizado pelo workflow. Nesse caso, a equipe deveria consultar a conversa e alterar manualmente a propriedade para Confirmado.

**Situação documentada:** atualização automática associada ao clique no botão foi demonstrada; confirmação recebida por texto exige conferência manual.

## 7. Reagendamento, cancelamento e falta

### 7.1 Reagendamento

O clique do paciente na opção de reagendamento não alterava automaticamente o status da consulta.

A equipe precisava:
1. entrar em contato com o paciente;
2. verificar a disponibilidade;
3. combinar a nova data e o horário;
4. atualizar manualmente os campos da consulta;
5. alterar o status para Reagendado.

Após a equipe atualizar o status, o fluxo apresentado enviava imediatamente uma mensagem de confirmação do reagendamento.

A reunião de 28/07/2026 registra que o envio da mensagem de reagendamento foi ajustado para ocorrer imediatamente após a alteração do status, em vez de aguardar até um dia antes da nova data.

### 7.2 Cancelamento

O status Cancelado era atualizado manualmente pela equipe, conforme a ocorrência.

As transcrições consultadas não detalham com segurança uma ação automática específica para todos os cenários de cancelamento. Por isso, este inventário registra a atualização manual e não atribui uma mensagem ou tarefa automática que não esteja comprovada.

### 7.3 Falta à consulta

O status Faltou também dependia de ação manual. A equipe deveria confirmar a ausência e aguardar o período de tolerância orientado nos treinamentos, mencionado como aproximadamente 15 a 30 minutos após o horário da consulta.

Depois de confirmar que o paciente não compareceu, a equipe alterava o status para Faltou. A partir dessa mudança, o workflow apresentado enviava uma mensagem perguntando se o paciente desejava reagendar.

A falta não era marcada automaticamente apenas pela passagem do horário, para evitar classificar incorretamente alguém que ainda poderia comparecer.

**Situação documentada:** reagendamento, cancelamento e falta exigem atualização manual; no reagendamento e na falta, foram demonstradas mensagens automáticas após a alteração do status.

## 8. Atualização da consulta após a conclusão do procedimento

### 8.1 Gatilho apresentado

Nas reuniões de 25/05/2026, 05/08/2026 e 09/10/2026, foi demonstrado que o fechamento do negócio de procedimento como realizado podia atualizar automaticamente o status da consulta para Realizado.

A equipe precisava concluir corretamente o registro do procedimento no pipeline correspondente. A atualização automática do status da consulta ocorria como consequência do fechamento do negócio conforme a regra apresentada.

As gravações não detalham integralmente todos os filtros internos. O critério técnico exato deve ser confirmado na configuração atual, especialmente para distinguir o fechamento do negócio da baixa do pagamento.

### 8.2 Situação do pagamento

O treinamento de julho distinguiu a situação do procedimento da situação do pagamento. Um procedimento podia ter sido realizado mesmo que o pagamento ainda não tivesse sido recebido.

Por isso, o fluxo de atendimento não deveria utilizar Não realizado para representar um procedimento efetivamente executado cujo pagamento estivesse pendente ou não pago.

**Situação documentada:** atualização automática da consulta para Realizado após fechamento do procedimento foi apresentada como configurada; o gatilho completo deve ser conferido no ambiente atual.

## 9. Atualização automática de datas de acompanhamento

### 9.1 Data da última consulta

Na reunião de 25/05/2026, foi demonstrado que a propriedade de última consulta era preenchida automaticamente a partir da data e do horário da consulta realizada.

A equipe foi orientada a não copiar manualmente a data quando o workflow já realizasse a atualização.

### 9.2 Data de retorno

Também foi demonstrada a atualização automática da propriedade de data do último retorno quando uma nova consulta era criada com o tipo Retorno e a data correspondente preenchida.

O registro de retorno deveria ser uma nova consulta, com data, horário e status próprios. Um protocolo com várias sessões não deveria ser classificado como Retorno apenas por envolver mais de um atendimento.

**Situação documentada:** atualização automática apresentada em maio e julho de 2026; critérios atuais das propriedades devem ser conferidos.

## 10. Pesquisa de satisfação e pós-consulta

### 10.1 Pesquisa de satisfação

Após a consulta ser atualizada para Realizado, foi demonstrado um workflow que aguardava aproximadamente uma hora e enviava uma pesquisa de satisfação.

As opções apresentadas incluíam:
- Excelente;
- Bom;
- Pode melhorar.

A resposta atualizava automaticamente uma propriedade de satisfação no registro do contato.

### 10.2 Resposta Excelente e convite ao Google

Na reunião de 05/08/2026, foi demonstrado que uma resposta Excelente podia iniciar uma mensagem de agradecimento e um convite para avaliar a clínica no Google.

Na reunião de 09/10/2026, foi relatado um problema para abrir o link de avaliação em dispositivos móveis. A inconsistência do endereço foi identificada e a correção foi mencionada durante a sessão, mas o resultado posterior precisa ser testado no modelo atualmente utilizado.

As transcrições consultadas não detalham com o mesmo nível de precisão todas as ações associadas às respostas Bom e Pode melhorar. Não são atribuídas mensagens ou tarefas específicas a essas opções sem evidência.

### 10.3 Mensagem de pós-consulta

As gravações apresentam prazos diferentes para a mensagem posterior ao atendimento:
- em 25/05/2026, foi mencionado envio no dia seguinte;
- em 05/08/2026, foi apresentada uma rotina com envio dois dias depois.

Na reunião de agosto, foi identificada uma situação em que o procedimento tinha ocorrido anteriormente, mas o status só foi atualizado dias depois. Como os atrasos começavam a contar após a atualização, a pesquisa e a mensagem de pós-consulta podiam ser enviadas muito próximas ou juntas.

A orientação foi concluir o registro do procedimento no dia em que o atendimento ocorresse, para que os prazos fossem contados corretamente.

**Situação documentada:** pesquisa de satisfação demonstrada com intervalo de aproximadamente uma hora; mensagem pós-consulta demonstrada, mas com divergência histórica de prazo entre um e dois dias. A configuração atual precisa ser conferida.

## 11. Conclusão automática de protocolo

Nos treinamentos de 05/08/2026 e 12/08/2026, foi demonstrada uma regra para conclusão de tratamentos organizados em várias sessões.

A mensagem de conclusão podia ser disparada quando:
- o tratamento estivesse marcado como Finalizado;
- a quantidade de sessões restantes estivesse igual a zero.

A equipe precisava atualizar manualmente as sessões realizadas e a situação do tratamento. O sistema calculava a quantidade restante a partir dos registros.

Foi orientado atualizar primeiro o protocolo para Finalizado, com zero sessões restantes, e depois fechar o negócio do procedimento como Realizado. A finalidade era evitar que a mensagem de conclusão do protocolo e a pesquisa de satisfação chegassem simultaneamente ou fora da sequência esperada.

**Situação documentada:** regra apresentada e demonstrada; campos, condições e ordem atual de execução devem ser testados no ambiente.

## 12. Reativação e classificação de pacientes inativos

### 12.1 Listas e automações de reativação

Nas reuniões de 13/05/2026 e 25/05/2026, foram apresentadas listas e automações relacionadas ao acompanhamento de pacientes sem retorno.

Há uma diferença entre os períodos mencionados nos registros:
- na apresentação das listas de segmentação de 13/05/2026, foram mostradas referências a 60, 90 e 120 dias;
- no treinamento de 25/05/2026 e no inventário de automações de marketing, foram mencionadas referências a 30, 60 e 120 dias.

A tentativa associada a 120 dias foi descrita como a última tentativa de contato. Também foi explicado que, após o ciclo e na ausência de interesse, o contato poderia ser atualizado para Paciente inativo.

As transcrições não permitem reconstruir integralmente todos os gatilhos, mensagens, filtros e intervalos. A cadência exata deve ser conferida nos workflows e nas listas atuais.

### 12.2 Critérios clínicos e operacionais

O período sem retorno não deveria ser aplicado da mesma forma a todos os tratamentos. A clínica mencionou procedimentos com intervalos de retorno maiores, como Botox, para ilustrar que três meses poderiam ser insuficientes em alguns casos.

A classificação de inatividade deve respeitar a rotina de cada procedimento e os critérios definidos pela clínica.

**Situação documentada:** listas e automações de reativação foram apresentadas; os prazos variam entre os registros consultados e precisam de validação na configuração atual.

## 13. Classificação de fidelidade, rótulos e resumo de interações

### 13.1 Classificação de fidelidade

Na reunião de 28/07/2026 e no treinamento de 06/08/2026, foi apresentada uma classificação de pacientes em categorias como Bronze, Prata, Ouro e VIP, relacionada aos valores registrados no histórico.

Foi demonstrado um exemplo de atualização de categoria Ouro para VIP quando os critérios correspondentes eram atendidos. As faixas exatas e os limites de cada categoria devem ser conferidos na propriedade calculada atual.

Essa classificação de fidelidade é diferente das pontuações de Lead Scoring denominadas Valor do Paciente e Conversão.

### 13.2 Rótulo automático de paciente e negócios associados

Na reunião de 28/07/2026, foi demonstrado que, quando um procedimento era criado e associado ao contato, um rótulo relacionado a Paciente podia ser aplicado automaticamente na visualização do contato.

Na reunião de 09/10/2026, foram apresentados rótulos para diferenciar negócios associados a procedimentos, protocolos e contas a receber.

O objetivo era facilitar a identificação do relacionamento e da natureza dos negócios associados ao registro do contato.

### 13.3 Resumo automático de interações

Na reunião de 28/07/2026, foi apresentado um recurso de inteligência artificial capaz de gerar resumo das interações registradas no histórico do contato, incluindo síntese da conversa e sentimento identificado.

A equipe recebeu orientação para registrar observações relevantes no histórico, pois a qualidade do resumo dependia das informações disponíveis.

O recurso foi demonstrado como apoio à consulta do histórico. Não deve ser interpretado como diagnóstico clínico, nem substitui os registros realizados pelos profissionais.

## 14. Lead Scoring: pontuações e atualização automática

No treinamento de 06/08/2026, foram apresentadas duas pontuações no ambiente HubSpot:
- Valor do Paciente;
- Conversão.

A pontuação Valor do Paciente considerava quantidade de procedimentos concluídos e valores associados. Entre os critérios identificados com clareza estavam:
- um procedimento concluído: 10 pontos;
- de dois a quatro procedimentos: 20 pontos;
- cinco procedimentos: 30 pontos;
- valor abaixo de R$ 2.000: 5 pontos;
- valor a partir de R$ 2.000 e abaixo de R$ 5.000: 15 pontos.

A pontuação Conversão considerava dados cadastrais preenchidos, interesse, interação com o site e status da consulta como Agendado. Foram também demonstradas penalizações de cinco pontos para cancelamento e quinze pontos para falta.

Algumas faixas financeiras e os limites numéricos da escala ABC não puderam ser identificados com segurança na transcrição. O documento técnico de Lead Scoring registra esses limites como pendentes de conferência.

A atualização das pontuações era apresentada como automática conforme os registros do CRM fossem alimentados. Isso não comprova aumento de conversão, melhoria de receita ou impacto comercial mensurável atribuível ao score.

## 15. Automações financeiras

### 15.1 Contas a pagar — faturas vencidas

Na reunião de 09/10/2026, foi apresentado um workflow na pasta Contas a pagar, descrito como responsável por marcar faturas vencidas quando a data de vencimento fosse ultrapassada.

A reunião comprova a apresentação do fluxo, mas não detalha todos os filtros, condições e ações secundárias. Esses elementos devem ser conferidos na configuração atual.

### 15.2 Contas a receber — liquidação de pagamentos de vendas

Na mesma reunião, foi apresentado um workflow na pasta Contas a receber, descrito como responsável por liquidar pagamentos de vendas.

A transcrição não detalha todos os critérios e campos utilizados. Portanto, não se deve afirmar que esse fluxo realiza a baixa automática de qualquer tipo de recebimento sem verificar sua configuração.

### 15.3 Baixa automática de parcelas de cartão já cadastradas

No treinamento de 06/08/2026, foi demonstrado um fluxo que acompanhava a data prevista de recebimento de uma parcela de cartão de crédito já cadastrada no pipeline Contas a receber.

Quando a data prevista chegava, a automação apresentada:
- reconhecia a data;
- atualizava o status para Recebido;
- copiava o valor da parcela para o campo de valor recebido;
- atualizava os campos relacionados à baixa do recebimento.

A demonstração se referia a parcelas de cartão de crédito. Não comprova que todas as formas de pagamento ou todos os registros atuais utilizem o mesmo fluxo.

### 15.4 Criação automática de todas as parcelas — pendente

Na reunião de 09/10/2026, a clínica solicitou que o cadastro de um procedimento ou protocolo parcelado gerasse automaticamente todos os negócios correspondentes às parcelas no pipeline Contas a receber.

Foram discutidas condições baseadas em forma de pagamento, condição parcelada, quantidade de parcelas e valor da parcela.

O responsável relatou limitações da licença para parcelamentos maiores, como oito ou dez vezes, e informou que ainda realizaria testes. A reunião não comprova a conclusão e publicação dessa automação.

É importante distinguir:
- **baixa de parcela cadastrada:** fluxo demonstrado para atualizar uma parcela quando chega a data prevista;
- **criação automática de todas as parcelas:** proposta em teste em outubro, sem implantação final comprovada.

## 16. Modelos, campanhas e recursos que não equivalem a workflows concluídos

### 16.1 Modelos utilitários de WhatsApp

Os modelos de WhatsApp demonstrados em junho foram criados ou editados no ambiente da Meta e integrados ao HubSpot. Entre os exemplos estavam lembretes, reagendamento e mensagens de protocolo.

Um modelo de mensagem é o conteúdo enviado. O workflow define quando e em quais condições esse modelo será utilizado. A preparação de um modelo não comprova, por si só, aprovação pela Meta ou existência de um workflow ativo.

### 16.2 Automação de aniversário

Na reunião de 13/05/2026, foram demonstradas listas mensais de aniversariantes e discutida a possibilidade de envio automático de uma mensagem.

A recomendação foi não ativar o envio naquele momento, pois as listas podiam conter contatos que não eram pacientes. A criação de um modelo e de um workflow específico seria necessária.

Não há comprovação nas gravações consultadas de que a automação de aniversário tenha sido posteriormente criada, aprovada ou publicada.

### 16.3 Agente de inteligência artificial para WhatsApp

Na reunião de 26/06/2026, foi apresentado um agente de inteligência artificial para atendimento pelo WhatsApp em fase de testes.

Foram relatadas situações em que a resposta automática poderia se sobrepor à interação humana. Foi discutida a necessidade de permitir que o atendente assumisse a conversa e interrompesse a resposta automática.

A gravação não comprova implantação final, estabilidade ou operação contínua do agente.

## 17. Processos e recursos que não foram comprovados como automação concluída

As gravações consultadas não permitem afirmar que as seguintes funcionalidades estejam implantadas:
- criação automática de um negócio de procedimento para cada consulta agendada;
- criação automática de uma tarefa padrão para todo novo lead, com título, tipo, prazo, horário, responsável e prioridade;
- envio automático de mensagem de aniversário;
- criação automática de todas as parcelas de qualquer parcelamento;
- agendamento automático de consulta pelo chatbot.

Nas reuniões de julho, a criação do negócio de procedimento ou protocolo foi apresentada como uma atividade realizada manualmente após consultar os contatos com status Agendado ou Confirmado.

A atribuição do proprietário, a confirmação de respostas por texto, o registro de reagendamento, cancelamento e falta, a conclusão do procedimento e a atualização de sessões também dependiam de ações da equipe.

## 18. Inventário consolidado

| Automação ou recurso | Gatilho ou condição apresentada | Ação automática | Participação manual necessária | Situação documentada |
|---|---|---|---|---|
| Criação por formulário/chatbot | Envio de formulário ou entrada pelo chatbot | Cria contato, identifica origem e classifica como Novo contato | Atribuir proprietário e conferir dados | Demonstrada/testada |
| Lembrete de consulta | Consulta Agendada com data, horário, profissional e WhatsApp | Envia lembrete um dia antes | Registrar e conferir agendamento | Demonstrada em treinamento |
| Confirmação de consulta | Clique no botão Confirmar consulta | Atualiza status para Confirmado | Atualizar manualmente quando a confirmação vier por texto | Demonstrada |
| Reagendamento | Equipe altera status após combinar nova data | Envia mensagem imediata | Negociar horário e atualizar registro | Demonstrada |
| Cancelamento | Equipe atualiza status para Cancelado | Nenhuma ação automática específica comprovada | Registrar cancelamento | Atualização manual |
| Falta à consulta | Equipe atualiza status para Faltou | Envia mensagem perguntando sobre reagendamento | Confirmar ausência e alterar status | Demonstrada; gatilho inicial manual |
| Consulta realizada | Negócio de procedimento fechado como realizado | Atualiza status da consulta | Concluir o negócio corretamente | Apresentada como configurada |
| Última consulta | Consulta/procedimento realizado | Atualiza data da última consulta | Manter dados de consulta corretos | Demonstrada |
| Data de retorno | Nova consulta com tipo Retorno | Atualiza propriedade de data do retorno | Criar consulta e selecionar o tipo correto | Demonstrada |
| Pesquisa de satisfação | Consulta atualizada para Realizado | Envia pesquisa após cerca de uma hora | Concluir registro de forma tempestiva | Testada/demonstrada |
| Resposta Excelente | Resposta positiva à pesquisa | Envia agradecimento e convite ao Google | Validar link e modelo | Demonstrada; link requer conferência |
| Pós-consulta | Consulta Realizada e atraso configurado | Envia mensagem posterior | Atualizar procedimento no momento correto | Demonstrada; prazo divergente |
| Reativação de pacientes | Ausência de retorno pelos períodos configurados | Mensagens de acompanhamento e possível classificação como inativo | Manter datas e tipo de tratamento atualizados | Apresentada; cadência divergente |
| Conclusão de protocolo | Finalizado e sessões restantes iguais a zero | Envia mensagem de conclusão | Atualizar sessões e situação do tratamento | Demonstrada |
| Classificação de fidelidade | Critérios de valor associados ao paciente | Atualiza categoria como Bronze/Prata/Ouro/VIP | Manter dados de origem corretos | Demonstrada; faixas a conferir |
| Lead Scoring | Atualização das propriedades e atividades do CRM | Atualiza pontuações Valor do Paciente e Conversão | Alimentar corretamente o CRM | Demonstrada; critérios parciais |
| Rótulos de paciente/negócio | Criação e associação de procedimentos ou negócios | Aplica rótulos para facilitar identificação | Criar e associar registros corretamente | Demonstrada |
| Resumo de interações | Histórico e atividades disponíveis | Gera resumo e sentimento | Registrar observações relevantes | Recurso de IA demonstrado |
| Contas a pagar | Fatura ultrapassa a data de vencimento | Atualiza situação para vencida | Cadastrar vencimento e valor corretamente | Workflow apresentado |
| Contas a receber — vendas | Processo de pagamento de venda | Atualiza situação de liquidação | Conferir dados da parcela e recebimento | Workflow apresentado; critérios a conferir |
| Baixa de parcela de cartão | Data prevista de recebimento de parcela já cadastrada | Atualiza para Recebido e copia valor recebido | Cadastrar parcela e data prevista | Demonstrada para cartão |
| Criação automática de parcelas | Registro de venda parcelada e propriedades preenchidas | Criar negócios correspondentes às parcelas | Conferir forma, quantidade e valor | Em teste; conclusão não comprovada |
| Aniversário | Lista baseada em data de nascimento | Mensagem de aniversário foi discutida | Identificar pacientes e preparar modelo | Não comprovada como ativada |
| Agente de IA para WhatsApp | Interação no canal WhatsApp | Resposta automatizada experimental | Atendente precisa poder assumir a conversa | Em fase de testes |
| Negócio automático por consulta | Consulta agendada ou confirmada | Criação automática do negócio não comprovada | Criar manualmente conforme rotina demonstrada | Não comprovada |
| Tarefa automática para todo lead | Entrada de novo contato | Tarefa padrão automática não comprovada | Definir atividade e responsável conforme rotina | Não comprovada |

## 19. Pendências e pontos de validação no ambiente atual

Para completar o inventário técnico e confirmar o estado vigente, devem ser conferidos:

1. **Formulários atuais:** testar se os formulários do site publicado geram ou associam contatos e preenchem origem e classificação inicial.
2. **Lembretes:** validar status, data, horário, profissional, telefone, modelo e atraso de um dia.
3. **Confirmação:** testar o botão e confirmar a atualização do status.
4. **Reagendamento:** verificar o gatilho e o modelo disparado após a equipe atualizar o status.
5. **Falta e cancelamento:** confirmar a tolerância de espera, o status manual e as mensagens associadas.
6. **Consulta realizada:** conferir a condição exata que atualiza o status quando o negócio é fechado.
7. **Datas de acompanhamento:** testar atualização de última consulta e data de retorno.
8. **Pesquisa e pós-consulta:** confirmar o intervalo atual, a prevenção de mensagens simultâneas e o link de avaliação no celular.
9. **Reativação:** resolver a divergência entre períodos de 30/60/120 dias e 60/90/120 dias e conferir filtros e mensagens atuais.
10. **Protocolos:** testar as condições de Finalizado e zero sessões restantes.
11. **Classificação e Lead Scoring:** conferir limites, faixas e critérios atualmente ativos.
12. **Resumo por IA:** confirmar disponibilidade, permissões e uso atual.
13. **Contas a pagar e a receber:** conferir gatilhos, propriedades e histórico recente de execução.
14. **Parcelas de cartão:** testar a baixa automática em um registro de exemplo.
15. **Criação de parcelas:** verificar se os testes realizados após 09/10/2026 concluíram a proposta e em quais condições.
16. **Negócios e tarefas:** consultar se existem workflows que criem negócios por consulta ou tarefas padrão para novos leads.

Até que essas verificações sejam realizadas, os itens devem permanecer classificados conforme a evidência histórica, sem presumir que todos continuam ativos ou sem falhas.

## 20. Privacidade e cuidados

As automações utilizam registros de contatos e podem envolver informações pessoais, clínicas, comerciais e financeiras. As evidências publicadas no repositório deverão:
- ocultar nomes, telefones, e-mails e identificadores de pacientes;
- não reproduzir prontuários, receitas ou informações clínicas;
- não exibir valores, parcelas ou pagamentos individualizados;
- remover credenciais, tokens e links administrativos;
- utilizar registros de teste ou capturas anonimizadas;
- respeitar as preferências e assinaturas de comunicação dos contatos.

As gravações completas permanecem no ambiente autorizado de Teams e SharePoint. O GitHub deve conter apenas evidências aprovadas para compartilhamento acadêmico.

## 21. Evidências relacionadas

As evidências de automações deverão ser organizadas conforme a solução e o processo:
- marketing e comunicação: evidencias/02-marketing-hub-pro/automacoes/;
- CRM, atendimento e vendas: evidencias/03-crm-e-vendas/processos/;
- processos financeiros: pasta correspondente às evidências de controle financeiro, quando disponíveis.

Registros de referência:
- **13/05/2026:** implementação HubSpot, listas, aniversariantes e reativação;
- **25/05/2026:** [Platform Consulting] Criação de procedimentos e fluxo de atendimento;
- **26/06/2026:** apresentação do agente de inteligência artificial para WhatsApp em fase de testes;
- **28/07/2026:** classificação de fidelidade, rótulos e resumo de interações;
- **05/08/2026 e 06/08/2026:** treinamentos de consultas, satisfação, protocolos, pontuação e recebimentos;
- **12/08/2026:** condições de utilização dos workflows de consulta;
- **09/10/2026:** [Treinamento Receitas Médicas] Dra Luiza & Hal Company, com apresentação de workflows financeiros e processos.

As capturas deverão indicar, quando possível, o nome do workflow, o gatilho, as condições e as ações. Dados pessoais e informações confidenciais devem ser ocultados.

## 22. Documentação técnica relacionada

| Documento | Conteúdo |
|---|---|
| solucoes/marketing-hub-pro/automacoes.md | Automações de comunicação, reativação e relacionamento |
| solucoes/marketing-hub-pro/segmentacao-de-contatos.md | Listas, filtros e critérios de segmentação |
| solucoes/marketing-hub-pro/lead-scoring.md | Pontuações Valor do Paciente e Conversão |
| solucoes/sales-hub-starter/automacoes.md | Workflows de CRM, consultas, protocolos e processos financeiros |
| solucoes/sales-hub-starter/pipelines.md | Pipelines, parcelas e processos de contas a pagar e receber |
| documentacao/07-marketing-digital.md | Consolidação acadêmica das atividades de marketing |
| documentacao/08-crm-e-processos-comerciais.md | Consolidação acadêmica do CRM e dos processos comerciais |

## 23. Síntese

As reuniões registram automações aplicadas à entrada e classificação de contatos, ao acompanhamento de consultas, à confirmação por botão, ao reagendamento, à falta, à atualização de consultas após procedimentos, às datas de acompanhamento, à pesquisa de satisfação, ao pós-consulta e à conclusão de protocolos.

Também foram demonstradas classificações de fidelidade, pontuações de leads, rótulos automáticos, resumo de interações por inteligência artificial e workflows financeiros para atualizar faturas vencidas, liquidar pagamentos de vendas e realizar a baixa de parcelas de cartão já cadastradas.

Uma parte importante do processo continuava sob responsabilidade da equipe: atribuir o proprietário, conferir dados, registrar agendamentos, atualizar cancelamentos e faltas, concluir procedimentos, informar sessões e preencher corretamente os dados financeiros.

As fontes também registram pendências e diferenças que precisam ser preservadas. Entre elas estão a divergência nos prazos de reativação, o prazo do pós-consulta, o erro relatado no link de avaliação, a limitação para criação automática de parcelas e a ausência de comprovação de tarefas automáticas para todo novo lead ou de negócios criados automaticamente para cada consulta.

Este inventário reúne os comportamentos demonstrados e os pontos que precisam de validação. A situação atual de cada workflow deve ser conferida diretamente no HubSpot antes de ser apresentada como operação vigente e integralmente validada.