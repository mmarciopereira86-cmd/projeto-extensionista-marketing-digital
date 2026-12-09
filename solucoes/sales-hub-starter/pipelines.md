# Pipelines do HubSpot Sales Hub Starter

## 1. Objetivo

Este documento descreve os pipelines de negócios apresentados e configurados no HubSpot para apoiar a operação da Clínica Dra. Luiza Lopes.

O conteúdo foi elaborado com base nos registros de configuração, validação e treinamento realizados em 16/07/2026, 20/07/2026, 12/08/2026 e 09/10/2026.

A documentação registra:
- a evolução da estrutura de pipelines ao longo da implementação;
- a finalidade de cada pipeline;
- a distinção entre procedimentos e protocolos;
- as etapas e propriedades mencionadas nas reuniões;
- os campos e dados necessários para registrar contas a pagar e contas a receber;
- as visualizações criadas para acompanhamento de parcelas;
- os pipelines adicionais de estoque;
- as automações associadas;
- as limitações e pontos que precisam de validação na configuração atual.

Os pipelines são tratados como estruturas de negócios do CRM. A existência de um pipeline não significa que todos os registros históricos tenham sido revisados ou que todas as etapas sejam atualizadas automaticamente.

## 2. Evolução da estrutura

A estrutura foi ampliada durante a implementação.

| Data | Estrutura apresentada | Observação |
|---|---|---|
| 16/07/2026 | Três pipelines: Procedimentos, Protocolos e Financeiro | Separação inicial dos registros de atendimento e das faturas de fornecedores |
| 20/07/2026 | Revisão dos pipelines de Procedimentos e Protocolos | Orientação para revisar negócios antigos e transferir para Protocolos os registros que representavam tratamentos recorrentes |
| 28/07/2026 | Validação de propriedades de contatos, empresas e negócios | Revisão dos campos utilizados nos procedimentos e nos processos relacionados |
| 09/10/2026 | Quatro pipelines principais: Procedimentos, Protocolos, Contas a pagar e Contas a receber | O processo financeiro passou a ser apresentado em dois pipelines separados |
| 09/10/2026 | Dois pipelines adicionais de estoque: Entrada e Saída | Estruturas operacionais independentes dos quatro pipelines principais |

A estrutura final apresentada em 09/10/2026 continha, portanto, quatro pipelines principais relacionados à operação de vendas e gestão, além dos dois pipelines adicionais de movimentação de estoque.

## 3. Conceito de pipeline e negócio

No ambiente apresentado, cada registro de negócio era associado a um pipeline e a uma etapa.

A equipe deveria selecionar o pipeline correto conforme a natureza do registro:
- procedimento avulso ou serviço que não corresponde a um protocolo recorrente;
- protocolo ou tratamento organizado em várias sessões;
- obrigação financeira a pagar;
- valor ou parcela a receber.

As propriedades do negócio complementavam a etapa do pipeline. Por exemplo, o estágio de um procedimento indicava se ele era novo, realizado ou não realizado, enquanto uma propriedade separada registrava a situação do pagamento.

Essa distinção é importante: a etapa do pipeline, o status do pagamento e o status da consulta não representam a mesma informação.

## 4. Pipeline Procedimentos

### 4.1 Finalidade

O pipeline Procedimentos foi destinado a registrar procedimentos que não são tratados como protocolos recorrentes.

Na configuração apresentada em 16/07/2026, foi explicado que o pipeline também poderia conter procedimentos com uma ou várias sessões, desde que o registro não fosse classificado como um protocolo.

A orientação foi manter o pipeline Procedimentos como opção padrão ao criar um negócio. Quando o registro correspondesse a um protocolo, a equipe deveria alterar manualmente para o pipeline Protocolos.

### 4.2 Etapas apresentadas

Na configuração de julho, foram apresentados os seguintes estados de acompanhamento:

| Etapa ou situação | Utilização explicada |
|---|---|
| Novo | Registro criado, antes da conclusão do procedimento |
| Procedimento realizado | Procedimento efetivamente executado |
| Não realizado | Procedimento que não chegou a ser realizado, conforme a ocorrência registrada |

A reunião também diferenciou a etapa do negócio do status do pagamento. Um procedimento poderia ter sido realizado e, mesmo assim, permanecer com pagamento não recebido. Nesse caso, a equipe deveria registrar a situação financeira na propriedade de pagamento e incluir observação quando necessário, sem classificar incorretamente como não realizado um procedimento que de fato ocorreu.

A nomenclatura e a configuração atual das etapas devem ser conferidas diretamente no pipeline vigente, pois as gravações registram a configuração apresentada em julho.

### 4.3 Procedimento realizado, não realizado e situação de pagamento

Durante a validação de 16/07/2026, a equipe discutiu como registrar uma situação em que o procedimento foi executado, mas o paciente ainda não efetuou o pagamento.

Foi decidido acrescentar uma opção específica de pagamento **Não pago**, separada de Pago, Pendente e Cancelado.

A orientação foi:
- utilizar a etapa de procedimento realizado quando o serviço realmente tiver sido executado;
- utilizar a situação Não pago quando o serviço tiver sido executado, mas o pagamento não tiver sido recebido;
- utilizar Não realizado quando o procedimento não tiver ocorrido;
- registrar uma observação explicando o motivo de uma ocorrência que não foi realizada ou de um pagamento não recebido;
- utilizar Cancelado quando houver cancelamento, conforme a situação do registro.

As opções de pagamento verbalmente discutidas incluíram Pago, Não pago, Pendente e Cancelado. A gravação não é uma exportação atual da propriedade, portanto as opções vigentes devem ser conferidas no HubSpot.

### 4.4 Campos e dados de acompanhamento

Os treinamentos demonstraram o preenchimento de informações relacionadas a:
- nome do procedimento;
- contato ou paciente associado;
- produto ou serviço realizado;
- valor do procedimento;
- forma e condição de pagamento;
- quantidade de sessões, quando aplicável;
- situação do procedimento;
- situação do pagamento;
- observações sobre a realização ou não realização.

A lista completa de propriedades e seus nomes internos não está integralmente disponível nas transcrições consultadas. O inventário definitivo dos campos deve ser conferido na ficha de negócio.

### 4.5 Procedimentos com várias sessões

Na reunião de 16/07/2026, foi explicado que um procedimento poderia possuir mais de uma sessão e que os campos de controle de sessões também seriam utilizados nesses casos.

A equipe foi orientada a informar a quantidade de sessões já realizadas. Conforme a explicação da reunião, o HubSpot calcularia o acompanhamento e atualizaria a situação do procedimento para Em andamento ou Finalizado.

Quando o registro representasse uma única sessão, a orientação era deixar os campos adicionais de controle de sessões em branco, conforme a configuração demonstrada.

A gravação não apresenta todos os nomes internos das propriedades ou a fórmula completa do cálculo. Esses detalhes devem ser verificados no registro atual.

## 5. Pipeline Protocolos

### 5.1 Finalidade

O pipeline Protocolos foi criado para separar tratamentos organizados em várias sessões ou em uma sequência recorrente de atendimentos.

Na reunião de 16/07/2026, a clínica e o responsável pelo projeto distinguiram:
- procedimento: atendimento ou serviço que pode corresponder a uma sessão ou a um conjunto de sessões sem ser classificado como protocolo;
- protocolo: tratamento estruturado em várias sessões ou em um conjunto fechado, como os exemplos discutidos de tratamentos capilares e tecnologias.

A separação tinha como finalidade facilitar a identificação e o acompanhamento dos registros, evitando que procedimentos avulsos fossem misturados com protocolos.

### 5.2 Seleção do pipeline correto

A orientação apresentada foi manter Procedimentos como pipeline padrão. Ao criar um registro de protocolo, a equipe deveria alterar o pipeline para Protocolos.

Na reunião de 20/07/2026, foi demonstrado que alguns negócios antigos ainda estavam registrados em Procedimentos, embora representassem protocolos. A equipe recebeu orientação para abrir esses registros e alterar o pipeline individualmente, conferindo a natureza de cada negócio.

### 5.3 Etapas e controle de sessões

Na configuração inicial, foi explicado que o pipeline Protocolos utilizaria estrutura semelhante à de Procedimentos, com identificação visual própria.

A reunião de 16/07/2026 também demonstrou propriedades para acompanhar sessões realizadas e a situação do tratamento, como Em andamento e Finalizado.

Não foi possível confirmar nas transcrições consultadas a lista completa e atual das etapas do pipeline Protocolos. Por isso, este documento não atribui nomes adicionais às etapas que não tenham sido claramente demonstrados.

### 5.4 Mensagem de conclusão do protocolo

Nos treinamentos sobre automações, foi apresentada uma regra relacionada ao encerramento de protocolos. Quando o tratamento estivesse marcado como Finalizado e a quantidade de sessões restantes fosse zero, o fluxo poderia enviar uma mensagem informando a conclusão.

A equipe foi orientada a manter a quantidade de sessões e a situação do tratamento corretas para evitar uma mensagem de conclusão antes do término real.

A lógica detalhada do workflow está documentada em solucoes/marketing-hub-pro/automacoes.md e no inventário geral de automações. A situação ativa atual deve ser conferida no ambiente.

## 6. Revisão e migração de negócios antigos entre Procedimentos e Protocolos

Na reunião de 20/07/2026, foi demonstrado que registros históricos de protocolos estavam misturados no pipeline Procedimentos.

A orientação foi revisar os negócios antigos e identificar quais realmente representavam protocolos. Um exemplo citado foi um tratamento capilar com várias sessões.

O procedimento explicado foi:
1. abrir o registro do negócio;
2. confirmar com a equipe se o registro correspondia a procedimento ou protocolo;
3. alterar o pipeline para Protocolos quando a natureza do negócio fosse de protocolo;
4. conferir a etapa após a mudança;
5. ajustar a etapa para refletir a situação real do tratamento, quando necessário;
6. salvar e revisar o resultado.

A reunião demonstrou que a mudança de pipeline podia alterar a etapa para Novo. Por isso, se o tratamento já estivesse concluído, a equipe precisaria ajustar a etapa para a situação realizada.

Também foi levantada a preocupação de que uma alteração pudesse disparar mensagens automáticas. O responsável verificou o exemplo demonstrado, mas a gravação não comprova que todos os registros históricos tenham sido revisados ou que toda possibilidade de disparo tenha sido eliminada.

A recomendação é não realizar alterações em massa sem verificar previamente os critérios e os workflows associados.

## 7. Pipeline Contas a pagar

### 7.1 Finalidade

O pipeline Contas a pagar foi apresentado para organizar faturas, obrigações e pagamentos que a clínica precisa realizar a fornecedores e outros credores.

Em julho de 2026, a estrutura financeira ainda era apresentada em um pipeline denominado Financeiro. Na reunião de 09/10/2026, o processo já era identificado separadamente como Contas a pagar.

### 7.2 Etapas apresentadas

Na configuração financeira de 16/07/2026, foram demonstradas as seguintes situações para as faturas:

| Etapa | Finalidade apresentada |
|---|---|
| Fatura em aberto | Obrigação cadastrada e ainda não paga |
| Vencida | Fatura cujo prazo de vencimento passou sem baixa do pagamento |
| Paga | Fatura cujo pagamento foi realizado e registrado |
| Cancelado | Fatura ou obrigação cancelada |

A equipe foi orientada a registrar a data de vencimento e atualizar a situação quando o pagamento fosse efetivamente realizado.

Na reunião de 09/10/2026, foi apresentada a automação que marcava faturas como vencidas quando a data de vencimento fosse ultrapassada. A automação de vencimento não substituía a conferência do pagamento pela equipe.

### 7.3 Campos e informações de controle

As reuniões demonstraram ou discutiram informações como:
- nome ou descrição da fatura;
- fornecedor associado;
- categoria da despesa;
- valor total;
- data de vencimento;
- data do pagamento;
- forma de pagamento;
- condição de pagamento;
- quantidade de parcelas, quando aplicável;
- conta ou estabelecimento relacionado ao pagamento;
- mês de referência da despesa;
- observações.

A reunião de 12/08/2026 mostrou que o valor total precisava estar preenchido no campo específico para aparecer nos relatórios. O preenchimento apenas do nome ou de outro campo de valor não era suficiente para alimentar corretamente os relatórios financeiros.

Também foi reforçada a necessidade de associar a fatura à empresa fornecedora correspondente. A falta dessa associação foi identificada como uma das causas de inconsistências nos relatórios.

### 7.4 Associação com empresas fornecedoras

A equipe foi orientada a manter o cadastro da empresa antes de lançar uma fatura de um fornecedor ainda não registrado.

A associação permitia consultar as obrigações por empresa e organizar a base de fornecedores. Os campos empresariais relacionados a razão social, CNPJ, setor e endereço estão documentados em crm-e-contatos.md.

### 7.5 Relatórios e acompanhamento

As reuniões demonstraram relatórios de:
- total de contas a pagar no mês;
- total de contas pagas;
- total de contas vencidas;
- evolução mensal dos pagamentos;
- despesas por categoria;
- despesas por mês de referência;
- listagem das contas cadastradas.

Esses relatórios dependiam do preenchimento correto do valor total, da categoria, do vencimento e da associação do fornecedor.

## 8. Pipeline Contas a receber

### 8.1 Finalidade

O pipeline Contas a receber foi apresentado em 09/10/2026 para organizar valores e parcelas que a clínica espera receber, especialmente os repasses relacionados a pagamentos parcelados.

A reunião explicou que o pipeline permitia acompanhar parcelas por paciente e por procedimento, inclusive quando o paciente já havia efetuado o pagamento por cartão, mas o valor seria repassado à conta bancária da clínica posteriormente.

Assim, é importante distinguir:
- pagamento efetuado pelo paciente;
- recebimento ou repasse previsto para a clínica;
- baixa do recebimento no controle financeiro.

### 8.2 Registro de uma parcela

Nos treinamentos de agosto e outubro, foi demonstrado o cadastro de uma parcela como um negócio separado no pipeline Contas a receber.

O exemplo de nomenclatura apresentado seguia o formato:
- nome do procedimento;
- identificação da parcela;
- total de parcelas.

Exemplo meramente ilustrativo: “Preenchimento — parcela 1 de 6”.

A parcela deveria estar associada ao paciente correspondente e ao registro de procedimento ou protocolo de origem, conforme o processo apresentado.

### 8.3 Campos demonstrados

As informações demonstradas para cada parcela incluíam:
- nome da parcela;
- paciente associado;
- procedimento ou protocolo de origem;
- valor da parcela;
- status do recebimento;
- conta ou estabelecimento de destino;
- forma de pagamento;
- condição de pagamento;
- número da parcela;
- data prevista para o recebimento;
- data efetiva do recebimento;
- valor efetivamente recebido.

Durante a demonstração, o status inicial da parcela foi apresentado como Pendente. Os campos de data e valor efetivamente recebidos deveriam ser preenchidos quando o repasse fosse identificado, conforme a rotina demonstrada.

Há uma diferença de nomenclatura entre os registros consultados: este documento registra **Pendente** como status inicial demonstrado, enquanto documentacao/11-controle-financeiro.md descreve exemplos com status inicial **A Receber**. As fontes não permitem concluir se os termos correspondiam a etapas do pipeline diferentes, a uma propriedade de status ou a versões distintas da configuração. Portanto, não devem ser tratados como sinônimos até que o campo e a etapa atuais sejam conferidos diretamente no HubSpot.

### 8.4 Data prevista e data efetiva

A equipe recebeu orientação para distinguir a data prevista de entrada do valor e a data efetiva em que o recebimento fosse registrado.

Nos exemplos de cartão de crédito, foi explicado que o repasse à clínica poderia ocorrer aproximadamente 30 dias depois da transação, conforme o calendário da operadora.

A data prevista era utilizada para acompanhar quando o valor deveria entrar no fluxo de caixa. A data efetiva e o valor recebido representavam a baixa do recebimento.

### 8.5 Baixa automática de parcelas já cadastradas

No treinamento de 06/08/2026, foi demonstrado um fluxo que acompanhava a data prevista de recebimento de uma parcela de cartão de crédito.

Quando a data chegava, a automação apresentada:
- reconhecia a data prevista;
- atualizava o status para Recebido;
- copiava o valor da parcela para o campo de valor recebido;
- atualizava os campos relacionados à baixa e ao fechamento do recebimento.

O treinamento explicou que esse comportamento se aplicava aos registros de cartão de crédito demonstrados. A gravação não deve ser interpretada como comprovação de que todas as formas de pagamento ou todos os registros atuais utilizam exatamente o mesmo fluxo.

### 8.6 Cadastro manual e visualizações de parcelas

Em 09/10/2026, foram apresentadas duas visualizações para consultar os parcelamentos por dia ou período do mês.

A equipe informou que ainda iniciaria o lançamento regular das parcelas nessas visualizações. O registro comprova que as visualizações foram criadas e demonstradas, mas não comprova o uso contínuo posterior.

### 8.7 Criação automática de todas as parcelas: limitação registrada

Na reunião de 09/10/2026, a clínica solicitou que, ao cadastrar um procedimento ou protocolo parcelado, o HubSpot criasse automaticamente todos os negócios correspondentes às parcelas.

O responsável explicou que a automação dependeria de condições corretamente preenchidas, incluindo:
- forma de pagamento;
- condição parcelada;
- quantidade de parcelas;
- valor da parcela.

Também foi relatada uma limitação da licença para gerar um número maior de negócios automaticamente, especialmente em parcelamentos de oito ou dez vezes.

O responsável informou que faria novos testes e validaria o comportamento posteriormente. A transcrição de 09/10/2026 não comprova que a criação automática de todas as parcelas tenha sido concluída e publicada.

Essa solicitação é diferente da automação de baixa de uma parcela já cadastrada, descrita na seção anterior.

### 8.8 Relatórios e acompanhamento

Os treinamentos apresentaram relatórios de:
- total a receber no mês;
- total já recebido;
- total vencido;
- recebimentos por mês;
- valores por forma de pagamento;
- valores por conta corrente;
- quantidade de parcelas;
- evolução mensal dos recebimentos.

A qualidade desses relatórios dependia do correto preenchimento das informações de valor, parcela, forma de pagamento, conta e datas.

## 9. Pipelines adicionais de estoque

Na reunião de 09/10/2026, foram demonstrados dois pipelines adicionais para movimentação de estoque:
- Entrada;
- Saída.

Esses pipelines não fazem parte dos quatro pipelines principais de vendas e processos financeiros descritos anteriormente. Foram apresentados como estruturas próprias para registrar movimentações.

### 9.1 Entrada de estoque

A entrada era registrada quando os produtos chegavam à clínica. Depois de preencher os dados da movimentação, a equipe deveria concluir o registro quando a entrada estivesse efetivamente lançada no estoque.

A etapa demonstrada foi descrita como:
- Entrada registrada;
- Concluída.

### 9.2 Saída de estoque

A saída era registrada quando os produtos deixavam o estoque. Após a movimentação e o registro, a equipe deveria concluir o lançamento.

A lógica apresentada também contemplava:
- Saída registrada;
- Concluída.

O responsável explicou que a movimentação não deveria permanecer indefinidamente na etapa registrada se a baixa já tivesse sido realizada.

Os campos detalhados, regras de lote, validade e localização são documentados separadamente em documentacao/10-controle-de-estoque.md.

## 10. Rótulos e identificação de negócios associados

Na reunião de 09/10/2026, foi demonstrado que, ao consultar um contato, a equipe conseguia identificar os negócios associados por meio de rótulos.

Foram apresentados rótulos para distinguir:
- procedimento;
- protocolo;
- contas a receber.

O objetivo era facilitar a consulta aos registros associados ao paciente sem precisar abrir todos os negócios individualmente.

A gravação mostra a apresentação desse recurso como identificação automática na visualização do contato. A configuração atual deve ser conferida diretamente no HubSpot.

## 11. Relação entre pipelines e automações

As reuniões apresentaram automações associadas aos seguintes processos:

| Processo | Comportamento demonstrado |
|---|---|
| Procedimentos | Ao concluir o negócio, o status da consulta podia ser atualizado para Realizado |
| Protocolos | Tratamento finalizado e sessões restantes iguais a zero podiam acionar mensagem de conclusão |
| Contas a pagar | Faturas podiam ser marcadas como vencidas conforme a data de vencimento |
| Contas a receber | Parcelas de cartão já cadastradas podiam ser marcadas como Recebidas quando a data prevista chegasse |
| Estoque - Entrada e Saída | Movimentações precisavam ser concluídas após o registro da entrada ou saída |

A criação automática de todos os negócios de parcelas de um parcelamento foi discutida em outubro, mas permaneceu sujeita a testes e limitações de licença. Não deve ser confundida com o fluxo de baixa de parcelas que já estavam cadastradas.

Os detalhes dos workflows estão documentados no inventário geral de documentacao/09-automacoes-e-workflows.md e nos documentos específicos de automação.

## 12. Cuidados para cadastrar e atualizar negócios

Com base nas orientações apresentadas, a equipe deveria:

1. selecionar o pipeline correto antes de salvar o negócio;
2. utilizar Procedimentos para serviços que não sejam protocolos;
3. alterar para Protocolos quando o tratamento for recorrente ou estruturado em várias sessões;
4. manter o nome do negócio claro e identificável;
5. associar o contato ou paciente correto;
6. conferir valores, forma e condição de pagamento;
7. registrar a situação real do procedimento, sem confundir não realizado com realizado e não pago;
8. preencher os dados de vencimento e pagamento das contas a pagar;
9. associar as contas a pagar ao fornecedor correto;
10. cadastrar cada parcela no pipeline Contas a receber conforme a rotina vigente;
11. distinguir data prevista e data efetiva do recebimento;
12. conferir os campos obrigatórios antes de utilizar os relatórios;
13. revisar os workflows associados antes de alterar negócios históricos ou etapas em massa.

Essas orientações sintetizam os treinamentos; não constituem comprovação de que todos os registros estejam atualmente preenchidos de forma uniforme.

## 13. Situação documentada e pendências

| Item | O que as reuniões demonstram | Validação necessária |
|---|---|---|
| Procedimentos | Pipeline para procedimentos não classificados como protocolos | Conferir nomes e etapas atuais |
| Protocolos | Pipeline separado para tratamentos recorrentes ou de várias sessões | Conferir etapas e propriedades atuais |
| Migração de negócios antigos | Necessidade de revisar registros de protocolos que estavam em Procedimentos | Confirmar se todos os registros antigos foram revisados |
| Status do procedimento | Situações como Novo, Realizado e Não realizado foram discutidas | Conferir os nomes atuais das etapas |
| Status do pagamento | Pago, Não pago, Pendente e Cancelado foram discutidos | Conferir opções atuais da propriedade |
| Contas a pagar | Faturas em aberto, vencidas, pagas e canceladas | Conferir etapas, campos e workflow atuais |
| Contas a receber | Registro de parcelas associadas a pacientes e procedimentos | Conferir etapas e propriedades atuais |
| Baixa automática de cartão | Fluxo apresentado para atualizar parcelas já cadastradas | Testar com registro de exemplo e conferir execução recente |
| Criação automática de parcelas | Solicitada e em teste em 09/10/2026, com limitações para parcelamentos maiores | Confirmar se houve implementação posterior |
| Visualizações de parcelas | Duas visualizações demonstradas em 09/10/2026 | Conferir filtros e utilização atuais |
| Pipelines de estoque | Entrada e Saída apresentados separadamente | Conferir etapas e campos no ambiente atual |
| Relatórios financeiros | Dependem de valores, datas, categorias e associações corretas | Revisar registros e filtros utilizados |

## 14. Evidências relacionadas

Registros utilizados:
- **16/07/2026 — [Configuração e validação de produtos] Dra Luiza & Hal Company:** criação dos pipelines de Procedimentos, Protocolos e Financeiro; etapas, status de pagamento, controle de sessões e distinção entre procedimento e protocolo.
- **20/07/2026 — [Validação de estrutura] Dra Luiza Lopes & Hal Company:** revisão dos negócios antigos e orientação para transferir registros de protocolos ao pipeline correspondente.
- **06/08/2026 — [Treinamento] Dra Luiza Lopes & Hal Company:** demonstração do acompanhamento e da baixa automática de parcelas de cartão já cadastradas.
- **12/08/2026 — [Treinamento + Encerramento de Projeto] Dra Luiza & Hal Company:** validação de campos de contas a pagar e contas a receber e identificação de dados necessários aos relatórios.
- **09/10/2026 — [Treinamento Receitas Médicas] Dra Luiza & Hal Company:** apresentação dos quatro pipelines principais, visualizações de parcelas, workflows financeiros e pipelines de estoque.

As gravações completas permanecem no ambiente autorizado de Teams/SharePoint. O GitHub deve conter somente capturas autorizadas e anonimizadas, sem dados de pacientes, valores financeiros individualizados ou informações administrativas restritas.

## 15. Síntese

A estrutura de negócios do HubSpot evoluiu de três pipelines iniciais, apresentados em julho de 2026, para quatro pipelines principais demonstrados em outubro: Procedimentos, Protocolos, Contas a pagar e Contas a receber. Também foram apresentados dois pipelines adicionais para movimentação de estoque, Entrada e Saída.

A separação entre Procedimentos e Protocolos foi definida para distinguir serviços não recorrentes de tratamentos organizados em várias sessões. O pipeline financeiro, inicialmente apresentado como uma estrutura única, foi dividido em Contas a pagar e Contas a receber. O primeiro organizava faturas e obrigações com fornecedores; o segundo controlava parcelas e valores previstos para entrada na conta da clínica.

As reuniões demonstraram etapas, propriedades, visualizações e automações associadas a esses processos. Também registraram limitações importantes: revisão de negócios históricos ainda necessária em julho, dependência de preenchimento correto dos campos financeiros e testes pendentes para criação automática de todas as parcelas em parcelamentos mais longos.

Este documento registra o que foi apresentado nas reuniões e as validações que permanecem necessárias. A nomenclatura, as etapas, os campos e o estado atual dos pipelines devem ser conferidos diretamente no HubSpot antes de serem descritos como definitivamente ativos e concluídos.