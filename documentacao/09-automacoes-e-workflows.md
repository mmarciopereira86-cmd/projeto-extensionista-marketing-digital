# 09 — Automações e Workflows

## 1. Objetivo

Este documento inventaria as automações e os workflows do ambiente HubSpot identificados nas reuniões e treinamentos do projeto da Clínica Dra. Luiza Lopes.

O objetivo é registrar, para cada fluxo, o evento que inicia o processo, as ações automáticas demonstradas, as atividades que continuam dependendo da equipe e a situação comprovada pelos registros.

As automações são descritas no nível do ambiente HubSpot sempre que a transcrição não identifica com segurança o produto ou a licença responsável. A confirmação de uso de Content Starter, Marketing Hub Pro e Sales Hub Starter não autoriza atribuir todos os workflows a um único Hub.

## 2. Critérios de documentação

As transcrições foram utilizadas para identificar o comportamento demonstrado ou explicado durante os treinamentos. Por isso, este inventário diferencia:

- **Configurado/demonstrado:** o registro apresenta o fluxo como existente ou mostra seu funcionamento.
- **Executado em teste:** houve teste ou exemplo prático durante a reunião.
- **Operação orientada:** a equipe recebeu instruções sobre quando preencher ou alterar propriedades para que o fluxo prossiga.
- **Em teste ou pendente:** a reunião registra limitações, falhas ou necessidade de validação posterior.
- **Não comprovado:** não há evidência suficiente para afirmar a situação atual ou o funcionamento contínuo.

A data de uma reunião não deve ser confundida com a data de criação do workflow. Quando a gravação mostra apenas uma automação já existente, a documentação registra a demonstração, sem presumir quando ela foi criada.

## 3. Automações relacionadas à entrada e classificação de contatos

### 3.1 Origem automática de contatos por formulário e chatbot

**Evidência principal:** reunião de 25/05/2026, intitulada *“[Platform Consulting] Criação de procedimentos e fluxo de atendimento”*.

A reunião apresentou que, quando um contato era criado por meio de formulário do site ou chatbot, a propriedade de origem era preenchida automaticamente de acordo com o canal de entrada. Também foi explicado que esses contatos recebiam automaticamente a classificação de **Novo contato**.

| Elemento | Descrição documentada |
|---|---|
| Evento de entrada | Criação de contato originada por formulário do site ou chatbot |
| Propriedades demonstradas | Origem do contato e classificação como Novo contato |
| Ação automática | Preenchimento da origem conforme o canal e atualização para Novo contato |
| Ação manual que permanece | A equipe revisa e complementa as demais informações do cadastro |
| Situação | Automação apresentada como existente e em funcionamento durante o treinamento |

A transcrição também esclarece que outras informações, como indicação e alguns dados de qualificação, continuavam dependendo de preenchimento manual.

**Limite:** o registro comprova o comportamento demonstrado para os formulários e chatbot mencionados naquela reunião. A relação exata com os formulários do site institucional publicado posteriormente deve ser validada separadamente.

## 4. Automações de acompanhamento de consultas e procedimentos

### 4.1 Atualização automática da consulta para realizada

**Evidência principal:** reunião de 25/05/2026.

Foi demonstrado um fluxo no qual o fechamento do negócio relacionado ao procedimento como realizado atualizava automaticamente o status da consulta para **Realizada**.

A orientação foi que a equipe não precisaria alterar manualmente essa situação após concluir o procedimento no registro correspondente.

| Elemento | Descrição documentada |
|---|---|
| Evento de entrada | Negócio/procedimento fechado como realizado |
| Ação automática | Atualização do status da consulta para Realizada |
| Ação manual que permanece | A equipe registra e conclui o procedimento conforme o fluxo de atendimento |
| Situação | Demonstrada como configurada no treinamento |

### 4.2 Confirmação de consulta

**Evidência principal:** reunião de 25/05/2026.

A reunião explicou que a equipe deveria registrar manualmente a consulta como **Agendada**. Quando o paciente confirmasse pelo fluxo de comunicação apresentado, o status seria atualizado automaticamente para **Confirmado**.

| Elemento | Descrição documentada |
|---|---|
| Evento inicial | Equipe registra a consulta como Agendada |
| Evento subsequente | Paciente confirma pelo mecanismo de comunicação apresentado |
| Ação automática | Atualização do status para Confirmado |
| Ação manual que permanece | Registrar o agendamento inicial |
| Situação | Comportamento demonstrado e orientado à equipe |

A gravação não indica que todas as mudanças de situação seriam automáticas. Os status de reagendamento, cancelamento e falta continuavam exigindo atualização manual pela equipe.

### 4.3 Reagendamento, cancelamento e falta

**Evidência principal:** reunião de 25/05/2026.

O treinamento explicou que as situações **Agendada**, **Reagendada**, **Cancelada** e **Faltou** precisavam ser administradas manualmente pela equipe.

Quando o paciente selecionasse a opção de reagendar, o status não seria alterado automaticamente. A equipe deveria verificar a disponibilidade, combinar o novo horário e atualizar o registro.

No caso de falta, a equipe deveria registrar manualmente o status como **Faltou**. A partir dessa atualização, o fluxo apresentaria uma mensagem perguntando se o paciente desejava reagendar a consulta.

| Situação | Responsável pela atualização | Comportamento apresentado |
|---|---|---|
| Agendada | Equipe | A equipe registra a consulta; o fluxo de confirmação pode atualizar para Confirmado |
| Reagendada | Equipe | Atualização manual após contato e definição de novo horário |
| Cancelada | Equipe | Atualização manual |
| Faltou | Equipe | Atualização manual; a mudança aciona mensagem sobre possibilidade de reagendamento |
| Realizada | Automação após conclusão do procedimento | Atualização automática a partir do fechamento do procedimento como realizado |

Esse desenho mantém a decisão sobre reagendamento e ausência sob controle da equipe, em vez de alterar o agendamento apenas com base em uma resposta automática do paciente.

### 4.4 Pesquisa de satisfação após a consulta

**Evidência principal:** reunião de 25/05/2026.

A gravação explicou que, depois que o procedimento fosse concluído e o status da consulta atualizado automaticamente para **Realizada**, o fluxo iniciaria o envio de uma pesquisa de satisfação. O intervalo de uma hora foi mencionado durante o treinamento.

A reunião também relatou que mensagens de pesquisa já haviam sido recebidas por contatos utilizados em testes, o que foi apresentado como evidência de que o fluxo estava disparando naquele momento.

| Elemento | Descrição documentada |
|---|---|
| Evento de entrada | Consulta/procedimento atualizado para Realizada |
| Ação automática | Disparo da pesquisa de satisfação |
| Intervalo mencionado | Aproximadamente uma hora após a atualização |
| Evidência | Relato de mensagens recebidas durante testes |
| Situação | Testada/demonstrada na reunião de 25/05/2026; operação atual a confirmar |

A documentação não presume que a pesquisa esteja funcionando sem falhas atualmente. Em 09/10/2026, a equipe relatou erro ao abrir o link de avaliação em dispositivos móveis, e a reunião identificou uma inconsistência no endereço do link de avaliação. A correção foi anunciada durante o encontro, mas seu resultado posterior precisa ser confirmado.

## 5. Automação de acompanhamento de pacientes inativos

**Evidência principal:** reunião de 25/05/2026.

Durante o treinamento foi mencionada uma automação de acompanhamento de pacientes inativos, com referências a etapas ou períodos de 30, 60 e 120 dias. A mensagem relacionada a 120 dias foi descrita como a última tentativa de contato. Também foi explicado que, após essa etapa e conforme a ausência de interesse, o registro poderia ser classificado automaticamente como paciente inativo.

A transcrição não detalha de forma inequívoca todos os intervalos, critérios e mensagens de cada etapa. Por isso, o inventário registra apenas o comportamento geral apresentado.

| Elemento | Descrição documentada |
|---|---|
| Evento de entrada | Contato/paciente que permanece sem retorno ou interação pelo período definido no fluxo |
| Acompanhamento | Etapas mencionadas como 30, 60 e 120 dias |
| Última tentativa mencionada | Comunicação associada ao marco de 120 dias |
| Ação automática descrita | Atualização para paciente inativo após o ciclo e ausência de interesse, conforme explicação do treinamento |
| Situação | Automação apresentada como existente; regras completas e operação atual a confirmar |

O período de retorno pode variar conforme o tipo de procedimento. Durante o próprio treinamento, a clínica observou que alguns tratamentos possuem intervalos maiores entre sessões ou retornos. Portanto, a classificação de inatividade deve respeitar as regras efetivamente configuradas e a rotina clínica.

## 6. Atualização automática de datas de acompanhamento

**Evidência principal:** reunião de 25/05/2026.

O treinamento também demonstrou propriedades de acompanhamento que eram preenchidas automaticamente:
- **Data da última consulta:** atualizada quando a consulta/procedimento era marcado como realizado;
- **Data de retorno:** preenchida a partir da informação de retorno registrada no processo correspondente.

A equipe foi orientada a não editar manualmente essas propriedades quando o fluxo as atualizasse. As informações eram apresentadas como histórico de acompanhamento do contato.

## 7. Automações relacionadas a processos financeiros e procedimentos

**Evidência principal:** reunião de 09/10/2026, intitulada *“[Treinamento Receitas Médicas] Dra Luiza & Hal Company”*.

Na reunião foram apresentados workflows organizados em pastas de processos, incluindo contas a pagar, contas a receber e procedimentos.

### 7.1 Atualização de faturas vencidas — contas a pagar

O treinamento apresentou um fluxo associado ao processo de contas a pagar para atualizar a situação de faturas quando estivessem vencidas.

A transcrição identifica a finalidade do workflow, mas não detalha integralmente o gatilho, os filtros, as propriedades e todas as ações internas. Esses detalhes deverão ser conferidos diretamente na configuração antes de documentar o fluxo técnico completo.

### 7.2 Liquidação de pagamentos de vendas — contas a receber

Também foi apresentado um workflow relacionado à liquidação ou atualização do pagamento de vendas no processo de contas a receber.

A reunião diferencia esse fluxo daquele utilizado para marcar faturas vencidas no contas a pagar. O inventário atual registra a finalidade apresentada, deixando os critérios técnicos específicos para conferência no ambiente.

### 7.3 Atualização de procedimento após consulta realizada

Na pasta de procedimentos, foi apresentado um workflow que alterava a situação do registro quando o negócio era fechado como consulta realizada.

Esse fluxo corresponde ao comportamento explicado no treinamento de 25/05/2026: o fechamento do procedimento como realizado atualiza o status da consulta e se relaciona ao disparo da pesquisa de satisfação.

A identificação do nome técnico exato do workflow e de seus filtros deve ser completada a partir da tela de configuração.

## 8. Automação de criação de parcelas — proposta em teste e limitação de licença

**Evidência principal:** reunião de 09/10/2026.

A equipe solicitou que, ao registrar um procedimento ou protocolo parcelado, o HubSpot criasse automaticamente os respectivos registros de parcelas no pipeline de contas a receber, evitando o lançamento manual de cada parcela.

Durante a reunião, foi apresentada uma alternativa de workflow baseada no reconhecimento de propriedades como:
- condição de pagamento;
- forma de pagamento;
- quantidade de parcelas;
- valor da parcela.

A ideia demonstrada era que, quando as condições estivessem preenchidas corretamente e identificassem um pagamento parcelado, o fluxo criasse um negócio associado ao paciente no pipeline de contas a receber.

Entretanto, o responsável pelo projeto relatou limitações da licença para cenários com maior quantidade de parcelas e informou que ainda precisava testar a configuração. A reunião combinou uma validação posterior com a equipe.

| Elemento | Descrição documentada |
|---|---|
| Evento proposto | Registro de procedimento ou protocolo com pagamento parcelado |
| Condições discutidas | Forma/condição de pagamento, quantidade de parcelas e valor de cada parcela |
| Ação pretendida | Criar automaticamente negócios correspondentes às parcelas em contas a receber |
| Limitação identificada | Limite da licença para cenários com maior quantidade de parcelas |
| Situação | Em teste na reunião de 09/10/2026; implantação final e validação não comprovadas pelos registros consultados |

Portanto, este fluxo não deve ser descrito como automação concluída ou plenamente operacional. A reunião demonstra a análise da alternativa e o reconhecimento da limitação, não a conclusão dos testes.

## 9. Inventário consolidado

| Automação ou workflow | Evento/gatilho identificado | Ação automática descrita | Evidência principal | Situação documental |
|---|---|---|---|---|
| Origem de contatos por formulário/chatbot | Criação de contato por formulário ou chatbot | Preenche origem e classifica como Novo contato | 25/05/2026 | Apresentada como existente |
| Confirmação de consulta | Paciente confirma consulta após registro como Agendada | Atualiza status para Confirmado | 25/05/2026 | Demonstrada e orientada |
| Reagendamento | Paciente solicita reagendamento | Não altera o status por si só; equipe atualiza após combinar horário | 25/05/2026 | Etapa manual |
| Mensagem após falta | Equipe altera status para Faltou | Dispara mensagem perguntando sobre reagendamento | 25/05/2026 | Demonstrada; status é manual |
| Consulta/procedimento realizado | Negócio fechado como realizado | Atualiza status da consulta para Realizada | 25/05/2026 e 09/10/2026 | Apresentada como configurada |
| Pesquisa de satisfação | Atualização para Realizada | Dispara pesquisa após intervalo mencionado de uma hora | 25/05/2026 | Testada/demonstrada; situação atual a confirmar |
| Acompanhamento de inatividade | Permanência sem retorno nos períodos do fluxo | Mensagens em etapas mencionadas como 30, 60 e 120 dias e classificação de inativo ao final | 25/05/2026 | Apresentada como existente; regras detalhadas a confirmar |
| Data da última consulta e data de retorno | Atualização de consulta/retorno | Preenche propriedades de acompanhamento | 25/05/2026 | Demonstrada |
| Faturas vencidas — contas a pagar | Condição de vencimento da fatura | Atualiza situação da fatura | 09/10/2026 | Workflow apresentado; critérios técnicos a conferir |
| Liquidação de vendas — contas a receber | Processo de pagamento de venda | Atualiza situação de liquidação | 09/10/2026 | Workflow apresentado; critérios técnicos a conferir |
| Criação automática de parcelas | Registro de venda parcelada e propriedades preenchidas | Criar negócios de parcelas no contas a receber | 09/10/2026 | Em teste; validação final não comprovada |

## 10. Pendências e pontos de validação

Os registros consultados apontam os seguintes itens que precisam de conferência no ambiente atual:

1. **Formulários do site publicado:** confirmar se os formulários atualmente publicados continuam gerando contatos e preenchendo origem e classificação automaticamente.
2. **Confirmação e reagendamento:** testar o comportamento atual de confirmação, reagendamento, cancelamento e falta.
3. **Pesquisa de satisfação:** testar o envio após a conclusão de consulta e verificar o endereço do link de avaliação, considerando o erro relatado em 09/10/2026.
4. **Inatividade:** conferir os intervalos, as mensagens e as condições reais do workflow de 30, 60 e 120 dias.
5. **Fluxos financeiros:** conferir os gatilhos e as ações dos workflows de contas a pagar e contas a receber.
6. **Criação automática de parcelas:** confirmar se os testes foram concluídos e em quais condições o fluxo funciona, especialmente para parcelamentos com maior número de parcelas.

Enquanto essas verificações não forem feitas, os itens devem permanecer classificados conforme as evidências históricas, sem presumir que todas as configurações continuam ativas ou sem falhas.

## 11. Privacidade e cuidados

Os workflows utilizam registros de contatos e podem estar associados a informações pessoais, clínicas e financeiras. As evidências publicadas neste repositório deverão:
- ocultar nomes, telefones, e-mails e identificadores de pacientes;
- não reproduzir conteúdo de prontuários, receitas ou informações clínicas;
- não exibir valores, parcelas ou informações financeiras individualizadas;
- remover credenciais, tokens e links administrativos;
- utilizar registros fictícios ou anonimizados em capturas de demonstração.

As gravações completas permanecem no ambiente de armazenamento autorizado. O GitHub deve conter apenas evidências aprovadas para compartilhamento acadêmico.

## 12. Evidências relacionadas

As evidências de automações deverão ser organizadas em `evidencias/02-marketing/automacoes/` quando relacionadas a marketing e em `evidencias/03-crm-e-vendas/processos/` ou nas pastas de processos correspondentes quando relacionadas ao CRM, atendimento ou financeiro.

Registros utilizados na elaboração deste documento:
- **25/05/2026:** *[Platform Consulting] Criação de procedimentos e fluxo de atendimento*.
- **09/10/2026:** *[Treinamento Receitas Médicas] Dra Luiza & Hal Company*.

A inclusão de capturas deverá mostrar, quando possível, o nome do workflow, gatilho, condições e ações, preservando dados pessoais e informações confidenciais.

## 13. Síntese

As reuniões registram automações aplicadas ao fluxo de contatos e atendimento, incluindo classificação de contatos originados por formulário e chatbot, confirmação de consultas, atualização de status após a realização de procedimentos, envio de pesquisa de satisfação, atualização de datas de acompanhamento e reativação de pacientes inativos.

Também foram apresentados workflows de atualização de faturas vencidas, liquidação de pagamentos de vendas e atualização de procedimentos. A criação automática de parcelas no contas a receber foi discutida como melhoria e permaneceu em teste em 09/10/2026 devido a limitações de licença e necessidade de validação.

A documentação diferencia os fluxos apresentados como existentes daqueles que estavam em teste ou dependiam de ações manuais. A situação atual de cada automação deverá ser confirmada diretamente no ambiente HubSpot antes de ser apresentada como operação vigente e validada.