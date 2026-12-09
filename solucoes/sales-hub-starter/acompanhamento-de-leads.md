# Acompanhamento de Leads, Responsáveis e Rotinas de Seguimento

## 1. Objetivo

Este documento descreve as práticas de acompanhamento de leads apresentadas no HubSpot da Clínica Dra. Luiza Lopes, incluindo atribuição do proprietário do contato, atualização dos status, acompanhamento de consultas e continuidade do atendimento.

A documentação utiliza principalmente as gravações de 16/06/2026, 20/07/2026, 28/07/2026, 05/08/2026 e 12/08/2026.

O objetivo é registrar:
- quem deve ficar responsável pelo contato;
- como acompanhar a evolução do lead;
- quais atualizações dependem da equipe;
- quais informações são atualizadas por automação;
- como manter o histórico do atendimento;
- como organizar as próximas ações sem presumir a existência de tarefas automáticas não comprovadas.

## 2. Atribuição do proprietário do contato

### 2.1 Contatos criados pelo formulário

No treinamento de 16/06/2026, foi demonstrado que o envio do formulário do site criava o contato automaticamente no CRM.

Apesar da criação automática, a gravação mostrou que o campo Proprietário poderia permanecer sem responsável definido. A orientação foi atribuir o contato à pessoa que efetivamente assumiria o atendimento.

O proprietário é importante porque:
- identifica quem está conduzindo o relacionamento;
- direciona a consulta e a continuidade do atendimento;
- permite que a conversa e o registro apareçam para o usuário responsável;
- ajuda a equipe a evitar contatos sem acompanhamento definido.

Durante a demonstração, foi explicado que a conversa associada ao contato deveria aparecer para a pessoa responsável, e não ficar vinculada a outro integrante da equipe que não estivesse conduzindo aquele atendimento.

### 2.2 Contatos criados manualmente

Na mesma reunião, foi demonstrada a criação manual de um contato. O campo Proprietário aparecia preenchido inicialmente com o usuário que estava logado no HubSpot.

A orientação foi conferir se o proprietário apresentado era realmente a pessoa que atenderia o contato. Caso contrário, a atribuição deveria ser ajustada conforme a divisão de trabalho da clínica.

### 2.3 Responsabilidade pelo acompanhamento

A regra demonstrada foi atribuir o contato a quem está efetivamente realizando o atendimento. A documentação não fixa nomes individuais como responsáveis permanentes, pois a distribuição de tarefas pode mudar conforme a escala e a organização interna da clínica.

## 3. Acompanhamento da evolução do lead

Na validação de 20/07/2026, foi apresentada uma padronização para acompanhar a jornada comercial do lead.

| Situação | Tipo de contato | Fase do ciclo de vida | Status do lead |
|---|---|---|---|
| Novo cadastro | Lead | Novo contato | Novo |
| Equipe iniciou tentativa de comunicação | Lead | Novo contato | Tentativa de contato |
| Existe conversa ativa, mas ainda não há consulta marcada | Lead | Novo contato | Em atendimento |
| Consulta efetivamente agendada ou confirmada | Paciente | Paciente ativo | Agendado |
| Não houve conversão em consulta | Conforme o histórico | Conforme o histórico | Perdido |

A equipe foi orientada a atualizar o status de acordo com a situação real do contato. O status Agendado só deveria ser utilizado quando a pessoa efetivamente convertesse o interesse em uma consulta.

Uma tentativa de mensagem sem resposta permanece como Tentativa de contato. Quando há uma conversa ativa, mas ainda não existe consulta, o status deve ser Em atendimento.

A estrutura completa dos campos e da jornada está detalhada em:
- crm-e-contatos.md;
- processos-comerciais.md.

## 4. Rotina de atualização do CRM

Na reunião de 20/07/2026, foi destacada a necessidade de atualizar o CRM imediatamente após cada atendimento, mensagem ou interação relevante.

A rotina apresentada inclui:
1. abrir o registro correto do contato;
2. conferir se os dados estão atualizados;
3. registrar a origem quando conhecida;
4. manter o proprietário coerente com a pessoa que conduz o atendimento;
5. atualizar o tipo de contato e a fase do ciclo de vida quando houver mudança real;
6. atualizar o status do lead após tentativa, conversa ou agendamento;
7. registrar o interesse e os procedimentos mencionados;
8. preencher data, horário, profissional e tipo de consulta quando houver agendamento;
9. manter o histórico e as observações necessárias;
10. evitar a criação de contatos duplicados.

A gravação alertou que deixar um paciente já atendido classificado como Lead, manter o status incorretamente em Novo ou não atualizar o ciclo de vida prejudicaria os relatórios, as listas e as ações de reativação.

## 5. Acompanhamento após o primeiro contato

A organização apresentada no treinamento de 25/05/2026 separava o atendimento em etapas, para facilitar a rotina da recepção e da equipe financeira.

A sequência explicada foi:
1. cadastrar e conferir os dados do contato;
2. identificar a origem;
3. verificar se a pessoa é lead ou paciente;
4. registrar se existe interesse e qual procedimento foi mencionado;
5. avançar para o agendamento quando a pessoa aceitar marcar;
6. registrar o resultado do atendimento;
7. manter o CRM atualizado para que o histórico possa ser consultado.

A gravação explica que as informações de origem, perfil, interesse, agendamento e acompanhamento foram organizadas em partes separadas da ficha do contato, para que a equipe pudesse seguir uma ordem lógica e não manter todas as informações misturadas em uma única área.

## 6. Agendamento e acompanhamento da consulta

### 6.1 Informações necessárias

O treinamento de 16/06/2026 demonstrou que, para o envio de mensagens relacionadas ao agendamento, era necessário preencher:
- data e horário da consulta;
- profissional responsável;
- tipo de consulta;
- status da consulta.

A gravação explicou que esses campos, em conjunto, eram utilizados pelo fluxo para identificar quando uma consulta estava agendada e qual mensagem deveria ser enviada.

### 6.2 Lembrete de consulta

Nos treinamentos de maio, junho e agosto, foi demonstrado o envio automático de um lembrete um dia antes da consulta, desde que os dados necessários estivessem preenchidos e o status estivesse como Agendado.

A mensagem utilizava informações do contato e da consulta, incluindo nome, data, horário e profissional responsável.

### 6.3 Confirmação

Quando o paciente clicava no botão Confirmar consulta, o status podia ser atualizado automaticamente para Confirmado.

Quando o paciente respondia por texto, sem clicar no botão, o status não necessariamente era atualizado pelo workflow. A orientação foi que a equipe conferisse a resposta e alterasse manualmente para Confirmado.

### 6.4 Reagendamento

Quando o paciente solicitava outra data, a equipe deveria primeiro confirmar a disponibilidade e combinar o novo horário. Depois de atualizar data e horário, deveria alterar o status para Reagendado.

No treinamento de 05/08/2026, foi demonstrado que essa alteração acionava imediatamente uma mensagem automática informando o reagendamento.

A equipe recebeu orientação para não alterar o status enquanto a nova data ainda estivesse sendo negociada.

## 7. Cancelamentos e faltas

### 7.1 Cancelamento

O status Cancelado era atualizado manualmente pela equipe, conforme a situação da consulta.

A orientação foi registrar o motivo quando conhecido, distinguindo cancelamento solicitado pelo paciente, cancelamento pela clínica, desistência ou ausência de resposta.

### 7.2 Falta à consulta

No treinamento de 05/08/2026, foi orientado aguardar aproximadamente 15 a 30 minutos após o horário da consulta antes de marcar o status Faltou, depois de confirmar que a pessoa não compareceu.

A alteração era manual. Após a equipe atualizar o status, o fluxo apresentado enviava uma mensagem perguntando se o paciente desejava reagendar.

Se o paciente não respondesse ou não reagendasse, a orientação foi manter o status Faltou para preservar o histórico e informar a equipe responsável.

### 7.3 Motivo da ausência e tolerância

O treinamento também demonstrou propriedades para registrar:
- tolerância de espera;
- motivo da ausência.

Esses campos deveriam ser preenchidos conforme a ocorrência. O motivo poderia indicar, por exemplo, problema de saúde, desistência, cancelamento pela clínica ou ausência de resposta.

## 8. Datas de última consulta e retorno

No treinamento de 25/05/2026, foram demonstradas propriedades de acompanhamento da consulta que eram atualizadas automaticamente pelo HubSpot.

### 8.1 Data da última consulta

Após a atualização do registro de consulta, a data da última consulta era preenchida com a data e o horário correspondentes ao atendimento realizado.

A equipe foi orientada a não preencher manualmente esse campo quando o fluxo já fazia a atualização.

### 8.2 Data de retorno

A data de retorno também era atualizada automaticamente quando o tipo de consulta estava classificado como Retorno e os dados da nova consulta eram registrados.

A orientação foi que o retorno deveria ser criado como uma nova consulta, com nova data, horário e status Agendado. O campo de data de retorno seria atualizado a partir desse registro.

### 8.3 Campos que permaneciam sob responsabilidade da equipe

O treinamento de 25/05/2026 destacou que as propriedades de última consulta e data de retorno eram atualizadas automaticamente. A equipe deveria concentrar a atualização manual nos campos de tolerância de espera e motivo da ausência, quando aplicáveis, além dos dados necessários para o novo agendamento.

## 9. Pacientes inativos e reativação

As reuniões de 13/05/2026 e 25/05/2026 apresentaram listas e automações de acompanhamento de pacientes sem retorno.

Foram mencionados períodos de referência de 30, 60 e 120 dias, com uma última tentativa de contato associada ao fluxo de 120 dias. A explicação apresentada foi que, quando não houvesse interesse após a última tentativa, a situação poderia ser atualizada automaticamente para Paciente inativo.

Na reunião de 12/08/2026, foi discutido que o intervalo de retorno não poderia ser aplicado da mesma forma a todos os tratamentos. Como exemplo, foi mencionado que alguns procedimentos, como Botox, podem ter um intervalo de retorno de aproximadamente seis meses.

Portanto, a equipe deveria considerar a natureza do tratamento antes de interpretar a ausência de retorno como inatividade. A cadência exata e os workflows de reativação devem ser consultados em automacoes.md na pasta do Marketing Hub Pro.

## 10. Divisão de responsabilidades entre atendimento e financeiro

Na reunião de 25/05/2026, foi apresentada uma divisão funcional da rotina:
- a equipe de recepção realizaria triagem, primeiro contato, atendimento e agendamento;
- a pessoa responsável pelo financeiro registraria e finalizaria as informações de pagamento;
- após o agendamento ou confirmação, a equipe responsável pelo cadastro dos negócios criaria o registro de procedimento ou protocolo no pipeline correspondente.

A reunião utilizou integrantes da clínica como exemplo da distribuição de atividades, mas este documento descreve as funções e não fixa nomes permanentes.

A equipe deveria manter a comunicação entre atendimento e financeiro para que o procedimento não ficasse sem histórico no CRM.

## 11. Registro do procedimento como continuidade do atendimento

Na reunião de 16/07/2026, foi apresentada a orientação para consultar os contatos com status de consulta Agendado ou Confirmado e criar o negócio correspondente no pipeline Procedimentos ou Protocolos.

A recomendação discutida foi:
1. filtrar os contatos com consulta agendada ou confirmada;
2. abrir o registro do contato;
3. criar o negócio correspondente;
4. associar o negócio ao paciente;
5. selecionar o pipeline correto;
6. manter a etapa inicial até que a realização seja concluída;
7. atualizar o resultado e a situação do pagamento de acordo com o que efetivamente ocorreu.

A reunião discutiu se a criação do negócio deveria ocorrer com a consulta apenas Agendada ou somente após Confirmada. A gravação apresenta ambas as opções em discussão e não estabelece com segurança qual critério permaneceu como rotina definitiva. Esse ponto precisa ser confirmado com a equipe e na configuração atual.

Os detalhes dos pipelines estão em pipelines.md.

## 12. Tarefas e atividades de seguimento

### 12.1 O que foi demonstrado

Nas gravações consultadas, há referências à área de tarefas e à necessidade de organizar atividades e pendências da equipe. Também há exemplos de atribuição do proprietário do contato e de acompanhamento por meio dos status e das propriedades de consulta.

Entretanto, as reuniões utilizadas para este documento não apresentam uma configuração completa e inequívoca de uma tarefa padrão para cada novo lead, com título, tipo, prazo, horário e responsável.

### 12.2 Automação de criação de tarefas

Não foi encontrada comprovação suficiente nas gravações consultadas de que, no projeto documentado nesta pasta, exista um workflow ativo que crie automaticamente uma tarefa genérica de acompanhamento para todo contato recebido.

Por esse motivo, este documento não registra como implementada uma tarefa com título, prazo ou prioridade específicos, nem reaproveita configurações que possam pertencer a uma versão anterior do projeto.

### 12.3 Validação necessária

Para completar essa parte do inventário, a configuração atual do HubSpot deverá ser consultada para confirmar:
- se existem tarefas padrão associadas à entrada de leads;
- se a criação ocorre manualmente ou por workflow;
- título e tipo da tarefa;
- prazo e horário;
- proprietário ou responsável;
- prioridade;
- condições de criação e reinscrição;
- histórico de execução.

Até que esses dados sejam confirmados, o acompanhamento documentado deve ser entendido como realizado pela atribuição do proprietário, pela atualização dos status, pelo registro das interações e pelas rotinas de consulta e agendamento.

## 13. Boas práticas de acompanhamento apresentadas à equipe

Com base nas orientações das reuniões, a rotina deve observar:

1. atribuir o contato à pessoa que efetivamente assumirá o atendimento;
2. conferir se o contato já existe antes de criar um novo registro;
3. atualizar o status logo após cada tentativa, conversa ou agendamento;
4. não marcar como Agendado antes de haver consulta efetivamente marcada;
5. conferir data, horário, profissional e tipo de consulta;
6. atualizar manualmente confirmação recebida por texto quando o botão automático não for utilizado;
7. só marcar Reagendado depois de confirmar a nova data;
8. registrar falta ou cancelamento de acordo com a ocorrência;
9. preservar o histórico quando a pessoa não comparecer ou não avançar;
10. verificar o tipo de tratamento antes de classificar um paciente como inativo;
11. manter o negócio de procedimento ou protocolo associado ao contato;
12. conferir as preferências de comunicação antes de enviar mensagens.

## 14. Situação documentada e pontos de validação

| Item | Evidência nas reuniões | Validação necessária |
|---|---|---|
| Proprietário do contato | Atribuição ao responsável pelo atendimento demonstrada em 16/06/2026 | Conferir regra atual de atribuição e distribuição entre usuários |
| Lead recém-chegado | Classificação como Lead, Novo contato e Novo apresentada em 20/07/2026 | Conferir consistência dos registros atuais |
| Tentativa de contato e atendimento | Status explicados e padronizados | Conferir utilização pela equipe |
| Agendamento | Data, horário, profissional, tipo e status demonstrados | Conferir campos obrigatórios e rotina vigente |
| Lembrete automático | Envio um dia antes demonstrado | Testar workflow e modelo atual |
| Confirmação | Botão atualiza status; resposta por texto exige atualização manual | Testar comportamento atual |
| Reagendamento | Mensagem imediata após atualização demonstrada | Conferir gatilho e modelo atual |
| Falta | Status manual após aproximadamente 15 a 30 minutos; fluxo envia mensagem | Confirmar intervalo e workflow atuais |
| Última consulta e retorno | Propriedades atualizadas automaticamente | Conferir regras vigentes |
| Reativação | Listas e cadência de 30, 60 e 120 dias apresentadas | Conferir critérios e mensagens atuais |
| Criação de tarefa padrão | Não comprovada nas gravações consultadas | Inspecionar workflows e tarefas atuais |
| Divisão atendimento/financeiro | Rotina funcional explicada em 25/05/2026 | Confirmar distribuição atual de responsabilidades |

## 15. Privacidade e segurança no acompanhamento

O acompanhamento de leads e pacientes envolve dados pessoais, dados de contato e informações relacionadas a consultas e procedimentos.

Para as evidências públicas do projeto:
- não publicar nomes, telefones, e-mails ou conversas reais;
- não divulgar datas e horários associados a pacientes identificáveis;
- não expor procedimentos ou histórico de atendimento individual;
- não anexar listas de leads ou pacientes;
- não publicar credenciais, tokens ou links administrativos;
- utilizar registros de teste ou capturas anonimizadas.

As informações completas devem permanecer no ambiente autorizado da clínica e ser acessadas somente por usuários que necessitem delas para suas atividades.

## 16. Evidências relacionadas

Registros utilizados:
- **16/06/2026 — [Platform Consulting] Treinamento fluxo de atendimento:** criação automática do contato pelo formulário, atribuição do proprietário e qualificação do lead.
- **20/07/2026 — [Validação de estrutura] Dra Luiza Lopes & Hal Company:** padronização de tipo de contato, ciclo de vida e status comercial; rotina de atualização do CRM.
- **25/05/2026 — [Platform Consulting] Criação de procedimentos e fluxo de atendimento:** divisão entre recepção e financeiro, organização do atendimento, acompanhamento de consultas e atualização automática das datas de última consulta e retorno.
- **05/08/2026 — [Treinamento] Dra Luiza Lopes & Hal Company:** teste de confirmação, reagendamento, falta, motivo da ausência e acompanhamento de protocolos.
- **12/08/2026 — [Treinamento] Dra Luiza Lopes & Hal Company:** revisão dos campos e discussão sobre períodos diferentes de retorno conforme o tratamento.

As gravações completas permanecem no armazenamento autorizado de Teams/SharePoint. O GitHub deve conter somente capturas aprovadas e anonimizadas.

## 17. Síntese

O acompanhamento de leads no HubSpot foi estruturado em torno da atribuição do proprietário do contato, da classificação da jornada comercial e da atualização contínua do CRM. O treinamento de 16/06/2026 mostrou que os contatos originados por formulário podiam ser criados automaticamente, mas precisavam receber o proprietário correspondente à pessoa que assumiria o atendimento.

A validação de 20/07/2026 definiu a sequência Novo, Tentativa de contato, Em atendimento e Agendado, com atualização do tipo de contato e do ciclo de vida quando o lead convertia em paciente. Os treinamentos também demonstraram como acompanhar consultas, confirmações, reagendamentos, faltas e retornos, distinguindo atualizações manuais das automáticas.

As reuniões de maio e agosto apresentaram listas e automações para reativação de pacientes, mas ressaltaram que os intervalos precisam considerar a natureza do tratamento. A rotina também foi dividida entre recepção, responsáveis pelo cadastro dos negócios e financeiro.

Não há comprovação suficiente nas gravações consultadas de uma tarefa genérica criada automaticamente para todo novo lead com título, prazo, horário e prioridade definidos. Por isso, essa funcionalidade foi deixada como ponto de validação no ambiente atual, sem reaproveitar configurações do projeto anterior.