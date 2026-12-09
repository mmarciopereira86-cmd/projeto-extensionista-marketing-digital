# Processos Comerciais e Jornada de Atendimento

## 1. Objetivo

Este documento descreve o processo comercial e a rotina de atendimento apresentados no HubSpot da Clínica Dra. Luiza Lopes.

O fluxo foi reconstruído principalmente a partir das reuniões de validação e treinamento de 16/07/2026, 20/07/2026 e 05/08/2026. O documento registra como os contatos deveriam ser classificados, acompanhados e convertidos em pacientes, além da transição entre o agendamento da consulta e o registro de procedimentos ou protocolos.

O objetivo é manter uma sequência clara entre:
- entrada do contato;
- classificação inicial;
- tentativa de contato;
- atendimento e qualificação;
- agendamento e confirmação;
- criação do registro de procedimento ou protocolo;
- atualização do resultado do atendimento;
- acompanhamento posterior.

Este documento descreve os procedimentos e orientações demonstrados nas reuniões. Não representa uma auditoria do processo atual nem comprova que todas as etapas sejam executadas de forma contínua por todos os usuários.

## 2. Registros de referência

| Data | Registro | Conteúdo relacionado |
|---|---|---|
| 16/07/2026 | [Configuração e validação de produtos] Dra Luiza & Hal Company | Relação entre agendamento, criação do negócio, procedimento realizado, não realizado e pagamento |
| 20/07/2026 | [Validação de estrutura] Dra Luiza Lopes & Hal Company | Padronização de tipo de contato, ciclo de vida e status do lead |
| 05/08/2026 | [Treinamento] Dra Luiza Lopes & Hal Company | Testes de status de consulta, confirmação, reagendamento, falta e atualização de registros |

## 3. Entrada do contato no CRM

Um novo contato podia chegar à clínica por diferentes canais, como:
- WhatsApp;
- formulário do site;
- chatbot;
- ligação;
- e-mail;
- Google;
- Instagram, Facebook ou TikTok;
- indicação;
- atendimento presencial.

A origem deveria ser registrada conforme o canal efetivamente utilizado. Nas reuniões de validação, foi orientado deixar o campo em branco quando a origem não pudesse ser identificada com segurança, em vez de preencher uma opção presumida.

Quando o registro ainda não correspondia a uma pessoa atendida pela clínica, ele deveria ser classificado como Lead.

## 4. Classificação inicial do contato

Na reunião de 20/07/2026, foi apresentada uma padronização com três propriedades diferentes. Elas representam dimensões distintas e devem ser atualizadas de acordo com a evolução real do relacionamento.

### 4.1 Tipo de contato

Identifica a natureza do relacionamento:
- Lead;
- Paciente;
- Fornecedor;
- Parceiro;
- Funcionário;
- Outro.

Um novo interessado que ainda não realizou consulta deveria ser classificado como Lead. Quando passasse a ser atendido pela clínica, o tipo deveria ser atualizado para Paciente.

### 4.2 Fase do ciclo de vida

Identifica o estágio mais amplo do relacionamento:
- **Novo contato:** pessoa cadastrada que ainda não realizou consulta;
- **Paciente ativo:** pessoa que já realizou consulta ou passou a ser atendida pela clínica;
- **Paciente inativo:** pessoa que já teve relacionamento com a clínica, mas está há um período sem retorno, conforme os critérios operacionais adotados.

A reunião de agosto discutiu que o tempo de retorno precisava considerar a duração de cada tratamento. Foi mencionado que três meses poderiam ser insuficientes em situações como Botox, cujo retorno pode ocorrer em intervalo mais longo. Portanto, o prazo de inatividade não deve ser aplicado indistintamente a todos os procedimentos.

### 4.3 Status do lead

Acompanha o andamento comercial do contato:
- **Novo:** contato recém-recebido;
- **Tentativa de contato:** a equipe iniciou uma tentativa de comunicação;
- **Em atendimento:** a equipe já está em conversa com a pessoa, mas ainda não há consulta agendada;
- **Agendado:** a pessoa converteu o interesse em uma consulta agendada;
- **Perdido:** não houve conversão em consulta, conforme a situação analisada.

Essas propriedades não devem ser confundidas. Por exemplo, um contato pode continuar sendo um Lead e estar como Novo contato no ciclo de vida enquanto seu status comercial avança de Novo para Tentativa de contato e depois para Em atendimento.

## 5. Jornada comercial do lead

A sequência apresentada na validação de 20/07/2026 foi:

| Etapa da jornada | Tipo de contato | Fase do ciclo de vida | Status do lead |
|---|---|---|---|
| Cadastro recebido | Lead | Novo contato | Novo |
| Primeira tentativa de comunicação | Lead | Novo contato | Tentativa de contato |
| Conversa ativa, sem consulta agendada | Lead | Novo contato | Em atendimento |
| Consulta efetivamente agendada ou confirmada | Paciente | Paciente ativo | Agendado |
| Não houve conversão em consulta | Conforme a situação do registro | Conforme histórico do contato | Perdido |

A reunião reforçou que o status Agendado só deveria ser utilizado quando o contato realmente tivesse convertido o interesse em uma consulta. Uma conversa ativa ou uma tentativa de contato ainda não representa agendamento.

Quando um contato antigo não possuía consulta registrada ou estava sem retorno havia um período relevante, foi demonstrado o uso combinado de tipo de contato Lead, fase de ciclo de vida Paciente inativo e status do lead Perdido. Essa combinação foi contextualizada para registros antigos e não deve ser aplicada automaticamente a qualquer lead novo.

## 6. Rotina de contato e atendimento

A equipe foi orientada a seguir uma rotina de atualização do CRM:

1. localizar ou cadastrar o contato;
2. conferir se já existe registro para evitar duplicidade;
3. confirmar nome, telefone, e-mail e demais informações disponíveis;
4. identificar e registrar a origem quando conhecida;
5. classificar o tipo de contato;
6. manter a fase do ciclo de vida coerente com o histórico;
7. atualizar o status do lead após cada tentativa ou conversa;
8. registrar o interesse ou procedimento mencionado;
9. avançar para Agendado somente quando houver consulta efetivamente marcada;
10. atualizar o registro imediatamente após cada atendimento, mensagem ou interação relevante.

A validação de 20/07/2026 destacou que deixar um paciente já atendido classificado como Lead, manter o status parado em Novo ou não atualizar a fase do ciclo de vida prejudicaria os relatórios, as listas e as ações de reativação.

## 7. Agendamento da consulta

Quando a pessoa demonstrava interesse e aceitava marcar uma consulta, a equipe deveria registrar:
- data da consulta;
- horário;
- profissional responsável;
- tipo de consulta, quando aplicável;
- procedimento ou interesse relacionado;
- status da consulta.

Durante o treinamento de 05/08/2026, foi demonstrada a utilização de mais de uma opção de procedimento e de profissional no registro. A clínica relatou situações em que o paciente realizava dois procedimentos no mesmo dia, com profissionais diferentes e horários distintos.

A reunião identificou uma limitação de visualização: embora fosse possível selecionar mais de um procedimento e mais de um profissional, o relatório não necessariamente deixava claro qual profissional realizaria cada procedimento específico. O responsável pelo projeto anotou a necessidade de avaliar uma propriedade complementar para representar essa relação.

**Situação registrada:** possibilidade de selecionar mais de um procedimento e profissional foi demonstrada; a apresentação individual de cada combinação de procedimento, horário e profissional foi identificada como ponto de melhoria.

## 8. Confirmação da consulta

No treinamento de 05/08/2026, foi explicado o funcionamento do lembrete automático e da confirmação.

O comportamento apresentado foi:
1. a equipe registra a consulta como Agendado;
2. o HubSpot envia um lembrete um dia antes da consulta;
3. a mensagem apresenta a opção de confirmar;
4. quando o paciente clica no botão **Confirmar consulta**, o status é atualizado automaticamente de Agendado para Confirmado.

Se o paciente responder por texto, sem utilizar o botão, a automação não necessariamente altera o status. Nesse caso, a equipe deveria conferir a resposta e atualizar manualmente para Confirmado, evitando perguntar novamente ao paciente algo que ele já confirmou por mensagem.

A equipe também recebeu orientação para revisar data, horário e profissional antes de marcar a consulta. Propriedades antigas deveriam ser limpas ou atualizadas para evitar disparos incorretos associados a informações anteriores.

## 9. Reagendamento

Quando o paciente solicita uma nova data, a equipe deve primeiro combinar e confirmar o novo horário.

Depois de definir a nova data, a equipe atualiza o registro da consulta para Reagendado e informa a data e o horário correspondentes.

No treinamento de 05/08/2026, foi demonstrado que essa alteração acionava uma mensagem automática imediata informando que a consulta havia sido reagendada.

A clínica também relatou preocupação com o envio de uma segunda mensagem no dia da consulta. Na reunião, foi discutida a manutenção da mensagem automática imediata e o envio manual de um lembrete adicional no dia, conforme a rotina da equipe.

**Cuidado operacional:** não alterar para Reagendado enquanto a nova data ainda estiver em negociação. A atualização do status aciona a comunicação automática apresentada no treinamento.

## 10. Cancelamento e falta à consulta

### 10.1 Cancelamento

O status Cancelado deve representar uma consulta que foi cancelada, conforme a situação informada pela clínica.

A equipe deve registrar o motivo quando essa informação estiver disponível e conferir se a consulta foi efetivamente cancelada, em vez de utilizar Cancelado para um caso que já tenha sido reagendado.

### 10.2 Falta

O treinamento de 05/08/2026 explicou que o status Faltou deveria ser utilizado quando o paciente não comparecesse e não apresentasse uma justificativa ou solicitação de reagendamento antes da consulta.

O procedimento demonstrado foi:
1. aguardar a janela de tolerância mencionada no treinamento, aproximadamente 15 a 30 minutos após o horário previsto;
2. confirmar que o paciente não compareceu;
3. atualizar manualmente o status de Confirmado para Faltou;
4. permitir que o fluxo envie uma mensagem solicitando o reagendamento.

Se o paciente reagendasse, a equipe atualizaria a consulta com a nova data e o status correspondente. Se não reagendasse, a orientação foi manter Faltou para preservar o histórico e comunicar a equipe responsável.

### 10.3 Motivo da ausência

O treinamento também apresentou campos para registrar a tolerância de espera e o motivo da ausência, como problema de saúde, cancelamento ou desistência, quando essa informação fosse conhecida.

O registro do motivo ajuda a diferenciar uma falta sem justificativa de situações em que o paciente avisou previamente ou houve cancelamento pela clínica.

## 11. Criação do negócio de procedimento ou protocolo

Na reunião de 16/07/2026, foi apresentada a divisão de atividades entre o atendimento inicial e o registro do procedimento no CRM.

A orientação demonstrada foi:
- a pessoa responsável pelo atendimento inicial realiza o contato, a qualificação e o agendamento;
- após o agendamento ou confirmação, a pessoa responsável pelo registro dos negócios consulta os contatos com status correspondente;
- cria o negócio no pipeline adequado;
- associa o negócio ao paciente;
- informa o nome do procedimento ou protocolo;
- mantém a etapa inicial como Novo até que a realização seja concluída.

Na reunião, foi discutido filtrar contatos Agendados e também foi sugerida a utilização de Confirmados para reduzir a criação de registros antes de haver confirmação do paciente. Portanto, o critério exato utilizado atualmente para iniciar a criação do negócio precisa ser conferido no ambiente e alinhado com a rotina da clínica.

### 11.1 Escolha entre Procedimentos e Protocolos

O pipeline Procedimentos era apresentado como padrão para registros de serviços. Quando o atendimento fosse um protocolo recorrente ou estruturado em várias sessões, a equipe deveria alterar o pipeline para Protocolos.

Essa escolha deveria ser feita no momento do cadastro, para que o histórico e os relatórios ficassem organizados corretamente.

Os detalhes das etapas e propriedades estão documentados em pipelines.md.

## 12. Atualização do resultado do procedimento

O negócio deveria permanecer em Novo enquanto a realização ainda não tivesse sido concluída.

Depois do atendimento, a equipe atualizaria as informações conforme o resultado real:

| Situação observada | Registro orientado |
|---|---|
| Procedimento foi realizado | Atualizar a etapa para Procedimento realizado e registrar a situação do pagamento |
| Procedimento não foi realizado | Atualizar para Não realizado e registrar o motivo em observação, quando conhecido |
| Procedimento foi realizado, mas o pagamento não foi recebido | Preservar a informação de que foi realizado e utilizar a propriedade de pagamento Não pago, conforme a estrutura discutida |
| Consulta foi cancelada antes da realização | Atualizar o status da consulta e o negócio de acordo com a situação real, sem registrar realização inexistente |

Na reunião de 16/07/2026, foi discutida a necessidade de uma opção Não pago, separada de Pago, Pendente e Cancelado. A finalidade era evitar que um procedimento efetivamente realizado, mas ainda não pago, fosse interpretado como não realizado.

A gravação apresenta uma discussão sobre a forma de registrar a etapa e o pagamento. Por isso, antes de utilizar essa tabela como procedimento operacional definitivo, a equipe deve conferir os nomes e as regras atuais das propriedades e etapas no HubSpot.

## 13. Controle de protocolos e sessões

Quando o negócio representasse um protocolo com várias sessões, a equipe deveria selecionar o pipeline Protocolos e preencher as propriedades de acompanhamento do tratamento.

No treinamento de 05/08/2026, foi explicado que a quantidade de sessões e o estado do tratamento deveriam ser atualizados conforme o avanço do protocolo.

Quando a quantidade de sessões restantes chegasse a zero e o tratamento estivesse marcado como Finalizado, o fluxo apresentado poderia disparar uma mensagem de conclusão.

A equipe deveria evitar marcar o tratamento como Finalizado antes de concluir as sessões, pois a atualização poderia acionar a mensagem de encerramento.

## 14. Histórico, acompanhamento e continuidade

As reuniões destacaram que o CRM deveria preservar o histórico de relacionamento, mesmo quando a pessoa não avançasse para uma consulta ou procedimento.

A equipe recebeu orientação para:
- registrar tentativas de contato;
- manter o status do lead atualizado;
- preservar a classificação do paciente;
- registrar consultas canceladas e faltas;
- manter negócios de procedimentos associados ao contato;
- preencher observações quando houvesse situações relevantes;
- atualizar dados de telefone e e-mail;
- evitar duplicidade de registros;
- utilizar a fase Paciente inativo conforme o período de retorno adequado ao tratamento.

O registro completo ajuda a clínica a consultar o que ocorreu com o contato e evita que uma pessoa seja considerada sem histórico quando já houve interação, consulta ou procedimento.

## 15. Assinaturas e preferências de comunicação

No treinamento de 05/08/2026, foi demonstrado que o contato possuía assinaturas separadas para comunicação por e-mail e WhatsApp, com categorias relacionadas a comunicações de marketing e promoções/ofertas.

A orientação foi conferir a preferência de comunicação adequada antes de utilizar e-mails ou mensagens. Para leads e pacientes, a equipe deveria selecionar a base e o tipo de comunicação correspondentes; fornecedores, funcionários e outros contatos administrativos não deveriam ser classificados automaticamente como público de marketing.

Também foi demonstrado que o próprio destinatário poderia cancelar ou gerenciar suas preferências a partir do e-mail recebido, e que essa alteração seria refletida no HubSpot.

A documentação registra o treinamento realizado, mas não substitui a verificação das permissões, assinaturas e requisitos aplicáveis a cada comunicação.

## 16. Responsabilidades demonstradas na rotina

Nas reuniões de julho, foi apresentada uma divisão funcional de tarefas entre:
- responsável pelo primeiro contato, triagem e agendamento;
- responsável pela conferência dos agendamentos e criação dos negócios de procedimentos ou protocolos;
- equipe que registra o resultado do procedimento, pagamento, cancelamento ou não realização;
- responsável pela manutenção da base e atualização de dados do contato.

A reunião de 16/07/2026 utilizou integrantes da equipe como exemplos práticos dessa divisão. Este documento descreve as funções e não fixa nomes de responsáveis, pois a distribuição atual de tarefas deve ser confirmada com a clínica.

## 17. Situação documentada e pontos de validação

| Processo | Evidência nas reuniões | Validação necessária |
|---|---|---|
| Entrada do lead | Canais e classificação inicial apresentados | Conferir formulários, chatbot e origem atualmente utilizados |
| Tipo de contato e ciclo de vida | Padronização apresentada em 20/07/2026 | Conferir consistência atual dos registros |
| Status do lead | Novo, Tentativa, Em atendimento, Agendado e Perdido explicados | Conferir nomes e uso atual |
| Agendamento | Data, horário, profissional e status demonstrados | Confirmar rotina atual e campos obrigatórios |
| Múltiplos procedimentos e profissionais | Seleção demonstrada em 05/08/2026 | Resolver a limitação de associação individual entre procedimento, horário e profissional |
| Lembrete | Envio um dia antes demonstrado | Conferir workflow e modelo publicados |
| Confirmação | Botão atualiza status automaticamente; texto livre requer conferência manual | Testar botão e atualização atual |
| Reagendamento | Mensagem automática imediata apresentada | Conferir workflow e rotina de lembrete adicional |
| Falta | Atualização manual após janela aproximada de 15 a 30 minutos e mensagem automática | Conferir tolerância, gatilho e modelo atuais |
| Criação do negócio | Orientação para registrar procedimento após agendamento/confirmação | Confirmar filtro atual utilizado pela equipe |
| Procedimento realizado | Atualização da etapa e informações de pagamento demonstradas | Conferir valores atuais das propriedades e workflows |
| Protocolo e sessões | Controle de sessões e conclusão apresentados | Conferir condições de finalização |
| Assinaturas de comunicação | Consulta e edição de preferências demonstradas | Conferir assinaturas de cada contato antes de novos envios |

## 18. Cuidados com privacidade e evidências

O CRM contém dados pessoais e informações sobre consultas, procedimentos e preferências de comunicação.

Para evidências públicas no GitHub:
- não publicar nomes, e-mails, telefones ou WhatsApp de pacientes;
- não divulgar datas e horários de consultas associados a pessoas identificáveis;
- não expor procedimentos, histórico clínico ou valores individuais;
- não publicar conversas privadas;
- não compartilhar credenciais, tokens ou links administrativos;
- utilizar registros de teste ou capturas anonimizadas;
- apresentar apenas informações agregadas quando necessário.

## 19. Evidências relacionadas

Registros utilizados:
- **16/07/2026 — [Configuração e validação de produtos] Dra Luiza & Hal Company:** divisão entre atendimento inicial e criação de negócios, procedimentos, protocolos, etapas e registro de pagamento.
- **20/07/2026 — [Validação de estrutura] Dra Luiza Lopes & Hal Company:** sequência de classificação comercial, transição de Lead para Paciente e atualização do ciclo de vida.
- **05/08/2026 — [Treinamento] Dra Luiza Lopes & Hal Company:** assinaturas de comunicação, lembrete, confirmação, reagendamento, falta, atualização de consulta e controle de protocolos.

As gravações completas permanecem no armazenamento autorizado de Teams/SharePoint. O GitHub deve conter somente capturas autorizadas e anonimizadas.

## 20. Síntese

O processo comercial apresentado no HubSpot começa com a entrada de um contato e sua classificação como Lead, Novo contato e status Novo. Conforme a equipe inicia a comunicação, o status evolui para Tentativa de contato e Em atendimento. Quando a pessoa converte o interesse em uma consulta efetivamente agendada, o tipo de contato passa a Paciente, a fase do ciclo de vida passa a Paciente ativo e o status comercial é atualizado para Agendado.

A rotina de atendimento inclui o registro da data, horário, profissional e status da consulta, o envio de lembrete, a confirmação por botão, o tratamento de reagendamentos e o registro de faltas ou cancelamentos. Algumas alterações acionam mensagens automaticamente; outras dependem de atualização manual da equipe.

Após o agendamento ou confirmação, foi demonstrada a criação do negócio correspondente no pipeline Procedimentos ou Protocolos, com associação ao paciente e atualização do resultado real do atendimento. A equipe também recebeu orientação para separar a situação do procedimento da situação do pagamento, preservando o histórico mesmo quando há não realização ou pagamento não recebido.

As reuniões comprovam a apresentação e o treinamento desse fluxo em datas específicas. Permanecem pontos que exigem conferência, como o critério atual para criar o negócio, a associação de múltiplos procedimentos a profissionais e horários, os nomes atuais dos status e os workflows ativos. Este documento registra a rotina demonstrada sem presumir que todas as configurações permaneçam inalteradas atualmente.