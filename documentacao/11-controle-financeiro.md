# 11 — Controle Financeiro

## 1. Objetivo

Este documento descreve os processos de contas a pagar e contas a receber apresentados e organizados no ambiente HubSpot utilizado pela Clínica Dra. Luiza Lopes.

A documentação aborda o registro de compromissos financeiros, fornecedores, vencimentos, pagamentos, parcelas e recebimentos, bem como as visualizações e os painéis utilizados para acompanhar os valores por período e por situação.

O objetivo foi apoiar a organização das informações financeiras operacionais da clínica e facilitar a consulta do que estava previsto para pagamento, do que já havia sido pago e dos valores a receber.

Este documento não caracteriza a implantação de um sistema contábil ou financeiro bancário, nem substitui os controles oficiais da clínica. Registra os processos e os recursos demonstrados no ambiente HubSpot, conforme as evidências disponíveis.

## 2. Contexto e evidências

As atividades financeiras foram demonstradas em reuniões e treinamentos realizados entre agosto e outubro de 2026.

Entre os principais registros consultados estão:
- reuniões de sincronização de 05/08/2026 e 06/08/2026, com demonstrações de registros financeiros, pagamentos e parcelas;
- treinamento de 06/08/2026, com orientação sobre cenários de pagamento e registros de parcelas a receber;
- reunião de 12/08/2026, com revisão dos campos financeiros e apresentação dos painéis de contas a pagar, contas a receber e visão financeira;
- reunião de 09/10/2026, com apresentação dos pipelines financeiros, visualizações, workflows e pontos de validação.

Os registros demonstram a estrutura do processo e exemplos utilizados durante os treinamentos. Os dados reais de pacientes, fornecedores, contas, valores, parcelas e instituições financeiras não são reproduzidos neste repositório.

## 3. Estrutura dos processos financeiros

Na reunião de 09/10/2026 foram apresentados os pipelines **Contas a Pagar** e **Contas a Receber** como parte da organização dos negócios no HubSpot.

A finalidade explicada foi:
- **Contas a Pagar:** organizar despesas e compromissos financeiros da clínica, incluindo valores de fornecedores e faturas.
- **Contas a Receber:** acompanhar os valores que a clínica ainda tinha a receber, incluindo parcelas relacionadas a procedimentos e protocolos.

Os processos utilizavam registros de negócios, propriedades personalizadas, associações e workflows. A documentação não presume integração bancária, conciliação automática com adquirentes ou substituição do sistema contábil da clínica.

## 4. Contas a pagar

### 4.1 Finalidade e registro

O pipeline de Contas a Pagar foi apresentado para registrar despesas e compromissos financeiros da clínica. Os treinamentos abordaram lançamentos relacionados a fornecedores, impostos, serviços e outras categorias de despesas.

A estrutura demonstrada considerava informações como:
- descrição ou identificação da despesa;
- categoria;
- fornecedor, quando aplicável;
- valor total;
- data de vencimento;
- situação do pagamento;
- data do pagamento;
- referência do período, quando utilizada;
- forma ou condição de pagamento, quando necessária ao registro.

Os campos específicos e sua obrigatoriedade devem ser conferidos na configuração atual do ambiente.

### 4.2 Preenchimento do valor total e fornecedor

Na reunião de 12/08/2026, foi identificada uma dificuldade na geração dos relatórios: alguns registros estavam sem o valor total preenchido em uma propriedade utilizada pelo painel. Embora a descrição e outras informações da despesa tivessem sido cadastradas, a ausência desse valor fazia com que os relatórios não apresentassem o montante esperado.

Durante o encontro, foi explicado que o campo do valor total precisava ser preenchido para que o dado fosse considerado nos relatórios. Também foi discutida a associação do fornecedor ao registro, pois essa informação era necessária para identificar a origem da despesa.

A equipe reconheceu que parte dos dados principais não estava sendo preenchida de forma completa. A reunião serviu para orientar o preenchimento e ajustar a compreensão dos campos.

### 4.3 Valor de parcela em despesas

Na reunião de 12/08/2026, foi discutido se o valor de parcela das contas a pagar deveria ser calculado automaticamente a partir da quantidade de parcelas.

A clínica informou que algumas despesas poderiam ser pagas no cartão, inclusive com possíveis taxas cobradas pelo estabelecimento ou fornecedor. Para evitar que um cálculo automático produzisse valores incorretos, foi acordado manter o valor da parcela como preenchimento manual no cenário apresentado.

Portanto, não se deve afirmar que o valor das parcelas de todas as contas a pagar era calculado automaticamente. A orientação registrada foi conferir e informar o valor correspondente ao pagamento real.

## 5. Contas a receber

### 5.1 Finalidade e vínculo com procedimentos e protocolos

O pipeline de Contas a Receber foi apresentado para acompanhar valores que a clínica ainda aguardava receber. A reunião de 09/10/2026 explicou sua relação com os pipelines de Procedimentos e Protocolos.

Foi esclarecido que o cliente poderia já ter efetuado o pagamento no cartão de crédito, mas a clínica receberia o valor da operadora/adquirente em datas posteriores. Assim, o registro de Contas a Receber permitia acompanhar a previsão de entrada no fluxo financeiro da clínica, sem confundir o pagamento realizado pelo cliente com o crédito efetivamente recebido pela clínica.

### 5.2 Cadastro das parcelas

Nos treinamentos de agosto, foi demonstrado o cadastro individual das parcelas no pipeline de Contas a Receber.

Para cada parcela, os exemplos apresentados consideravam informações como:
- negócio ou procedimento associado;
- paciente associado ao registro;
- identificação da parcela, por exemplo, parcela 1 de um total;
- valor da parcela;
- forma de pagamento;
- status de recebimento;
- data prevista para recebimento;
- conta ou referência financeira, quando aplicável;
- valor efetivamente recebido e data de recebimento, para a baixa.

Os registros de agosto explicaram que, no cenário de cartão parcelado, o cliente já havia pago à vista para a operadora, enquanto a clínica receberia as parcelas em datas posteriores. Por isso, cada parcela era lançada separadamente para acompanhar os recebimentos previstos.

Os exemplos numéricos utilizados nos treinamentos serviram apenas para demonstrar o fluxo e não devem ser reproduzidos como valores reais de pacientes ou da clínica.

### 5.3 Diferença entre valor a receber e valor recebido

A documentação e os treinamentos distinguiram:
- **A receber:** valor previsto, ainda aguardando crédito para a clínica;
- **Recebido:** valor cuja entrada foi registrada e cuja situação foi baixada no processo.

Essa distinção é importante para que os relatórios não confundam a data da venda ou do pagamento do cliente com a data em que o valor efetivamente entra no fluxo financeiro da clínica.

### 5.4 Formas e condições de pagamento

Os treinamentos discutiram cenários de pagamento por Pix, dinheiro, cartão de débito e cartão de crédito, incluindo situações à vista, parceladas ou com pagamento parcial.

Foi apresentada uma matriz orientativa para o preenchimento de propriedades de pagamento nos pipelines de Procedimentos e Protocolos. A matriz diferenciava, entre outros cenários:
- pagamento à vista;
- pagamento parcelado;
- pagamento parcial;
- entrada seguida de parcelas;
- valor de taxa associado ao cartão, quando aplicável.

A orientação enfatizou o preenchimento coerente da forma de pagamento, condição, valor de entrada, quantidade de parcelas, valor da parcela, data do pagamento e situação. Campos não aplicáveis ao cenário deveriam permanecer vazios, conforme a orientação específica do treinamento.

Os critérios exatos devem ser conferidos na matriz operacional vigente antes de serem tratados como regra atual.

## 6. Parcelamentos e previsão de recebimentos

### 6.1 Parcelas de cartão de crédito

Nos treinamentos de 06/08/2026 e 12/08/2026, foi demonstrado o acompanhamento de parcelas de vendas realizadas no cartão de crédito.

A equipe foi orientada a cadastrar cada parcela no pipeline de Contas a Receber, com sua data prevista de recebimento. A gravação de 12/08/2026 mostrou um exemplo em que a parcela foi associada ao contato e ao procedimento, e a data de recebimento foi definida considerando o prazo informado para o crédito.

### 6.2 Parcelas de Pix ou dinheiro

Também foram apresentados cenários de recebimentos parcelados diretamente pela clínica, por Pix ou dinheiro. Nesses casos, a previsão de recebimento dependia dos pagamentos que o cliente ainda realizaria.

Os painéis demonstrados separavam valores por forma de pagamento, permitindo acompanhar os valores previstos e os recebidos de acordo com os registros efetuados.

A existência de um relatório específico não comprova que todos os lançamentos tenham sido cadastrados ou conferidos. A qualidade do resultado depende do preenchimento correto das propriedades e datas no registro de cada operação.

### 6.3 Criação automática de parcelas — limitação identificada

Na reunião de 09/10/2026, a clínica solicitou que o registro de um procedimento ou protocolo parcelado gerasse automaticamente todas as parcelas no pipeline de Contas a Receber.

Foi discutida uma alternativa baseada em condições de pagamento, forma de pagamento, quantidade de parcelas e valor da parcela. Entretanto, o responsável pelo projeto relatou limitações da licença para situações com quantidades maiores de parcelas e informou que ainda precisava realizar testes adicionais.

Assim, a criação automática de todos os registros de parcelas não é descrita neste documento como uma entrega plenamente concluída. A reunião de 09/10/2026 comprova que a alternativa foi discutida e que havia limitações e validações pendentes.

## 7. Workflows financeiros apresentados

Na reunião de 09/10/2026 foram demonstrados workflows organizados em pastas de processos financeiros.

### 7.1 Atualização de faturas vencidas — Contas a Pagar

Foi apresentado um workflow com finalidade de identificar faturas vencidas e atualizar sua situação no processo de Contas a Pagar.

A transcrição não descreve todos os filtros, propriedades e ações técnicas do fluxo. Esses detalhes devem ser conferidos na configuração do workflow antes de uma descrição técnica mais específica.

### 7.2 Liquidação de pagamentos de vendas — Contas a Receber

Também foi apresentado um workflow relacionado à liquidação de pagamentos de vendas no processo de Contas a Receber.

A reunião diferenciou essa automação daquela utilizada para marcar faturas vencidas no Contas a Pagar. O fluxo foi apresentado como existente no ambiente, mas sua operação atual deve ser confirmada diretamente na configuração e no histórico de execução.

### 7.3 Baixa de parcelas por data prevista

Nos treinamentos de agosto foi demonstrado um workflow associado às parcelas cadastradas no Contas a Receber. Conforme a explicação, quando a data prevista de recebimento chegasse, o fluxo atualizaria o status para Recebido, copiaria o valor da parcela para o campo de valor recebido e registraria a data de fechamento/recebimento.

A reunião de 12/08/2026 mostrou um exemplo de teste em que o fluxo foi apresentado como configurado para realizar a baixa automática da parcela na data informada.

Esse comportamento foi demonstrado em um cenário de cartão de crédito. A aplicação do mesmo fluxo a todos os meios de pagamento ou a todos os cenários não deve ser presumida.

## 8. Painéis e relatórios financeiros

### 8.1 Painel de Contas a Receber

Na reunião de 12/08/2026 foi apresentado um painel específico para acompanhar Contas a Receber. Entre as informações demonstradas estavam:
- total previsto para receber no mês;
- total efetivamente recebido;
- valores vencidos;
- evolução dos recebimentos por mês;
- valores por forma de pagamento;
- valores por conta ou referência financeira;
- quantidade de parcelas por período.

O objetivo apresentado era permitir que a equipe consultasse os recebimentos previstos e realizados por período, com destaque para a visão mensal.

### 8.2 Painel de Contas a Pagar

Também foi apresentado um painel específico para as despesas. Os relatórios demonstrados incluíam:
- total de contas em aberto no mês;
- total de contas pagas;
- valores vencidos;
- evolução mensal dos pagamentos;
- despesas por categoria;
- despesas por mês de referência;
- listagem das contas registradas.

A reunião destacou a importância de informar o valor total e associar o fornecedor ao registro para que os dados fossem corretamente refletidos nos relatórios.

### 8.3 Visão Financeira

Na reunião de 12/08/2026 foi apresentado um terceiro painel, denominado **Visão Financeira**, planejado para reunir os principais indicadores de contas a pagar e contas a receber em uma visão consolidada.

O painel foi descrito como uma forma de facilitar a consulta das entradas e saídas financeiras, reunindo os relatórios considerados mais relevantes para a rotina da clínica.

A transcrição registra que a configuração da Visão Financeira ainda estava em ajuste durante aquele encontro. Portanto, sua situação final deve ser confirmada no ambiente atual antes de ser descrita como concluída.

## 9. Qualidade dos dados e consistência dos relatórios

As reuniões identificaram que o funcionamento dos relatórios dependia diretamente do preenchimento dos campos corretos.

Em 12/08/2026, foi demonstrado que a ausência do valor total em alguns registros de Contas a Pagar impedia que os valores aparecessem corretamente nos relatórios. Também foi discutida a importância de associar o fornecedor e preencher datas e valores conforme o processo.

Em 09/10/2026, durante a consulta dos relatórios de Contas a Receber, foi observada uma inconsistência na visualização do total esperado para determinado período. A equipe realizou uma conferência adicional dos registros e foi mencionado que seria feita uma verificação do relatório.

Essas ocorrências demonstram que a construção do painel precisava ser acompanhada de padronização no preenchimento e validação dos dados de origem.

## 10. Treinamentos e orientação da equipe

Os treinamentos financeiros incluíram:
- demonstração de registros de Contas a Pagar e Contas a Receber;
- orientação sobre fornecedores, valores totais e vencimentos;
- diferenciação entre valor previsto e valor recebido;
- cadastro de parcelas no pipeline de Contas a Receber;
- preenchimento de cenários de pagamento por Pix, dinheiro e cartão;
- apresentação dos painéis e filtros financeiros;
- explicação de workflows de vencimento e liquidação;
- identificação de campos incompletos que afetavam os relatórios.

A equipe também recebeu orientação para utilizar uma matriz de preenchimento com exemplos de diferentes cenários de pagamento. O material deveria apoiar a rotina de registro e reduzir divergências no preenchimento.

A realização de treinamento não comprova, por si só, a adoção contínua do processo pela equipe ou a conciliação dos dados com extratos bancários e documentos contábeis.

## 11. Cronologia das atividades financeiras

| Data | Registro | Conteúdo financeiro documentado |
|---|---|---|
| 05/08/2026 | Sincronização | Demonstração de registros financeiros e parcelas a receber |
| 06/08/2026 | Treinamento e demonstração | Registro de cenários de pagamento, parcelas e acompanhamento financeiro |
| 12/08/2026 | Treinamento e revisão | Ajustes de campos, fornecedores, valores totais, painéis de Contas a Pagar e Contas a Receber e visão financeira |
| 09/10/2026 | Treinamento de processos e negócios | Apresentação dos pipelines financeiros, workflows, visualizações e limitações da automação de parcelas |

As datas indicam os encontros em que os temas foram registrados. Não são necessariamente as datas em que cada propriedade, painel ou workflow foi criado.

## 12. Situação das funcionalidades documentadas

| Item | O que os registros permitem afirmar | Ponto de validação |
|---|---|---|
| Pipeline de Contas a Pagar | Estrutura e relatórios foram apresentados | Conferir cadastros, valores e fornecedores atuais |
| Pipeline de Contas a Receber | Estrutura, parcelas e relatórios foram demonstrados | Conferir registros e recebimentos atuais |
| Preenchimento de valores totais | Necessidade de preenchimento foi identificada e orientada | Verificar se os registros históricos foram corrigidos |
| Associação de fornecedores | Campo e sua importância foram demonstrados | Confirmar consistência dos vínculos |
| Cadastro individual de parcelas | Procedimento foi demonstrado e utilizado em exemplos | Conferir completude dos lançamentos reais |
| Baixa automática por data | Workflow apresentado em cenário de teste de cartão | Validar histórico de execução e meios de pagamento abrangidos |
| Workflows de faturas vencidas e liquidação | Finalidades dos fluxos apresentados em 09/10 | Conferir gatilhos, filtros e ações na configuração atual |
| Painel de Contas a Receber | Relatórios mensais e por forma de pagamento apresentados | Conferir filtros, dados e atualidade dos valores |
| Painel de Contas a Pagar | Relatórios de abertos, pagos, vencidos e categorias apresentados | Conferir preenchimento e consistência dos registros |
| Visão Financeira | Painel consolidado apresentado como em ajuste | Confirmar configuração e disponibilidade atual |
| Criação automática de todas as parcelas | Alternativa discutida, com limitações de licença | Testes e validação final não comprovados |

## 13. Limites da documentação

Para evitar interpretações incorretas, este documento observa os seguintes limites:

1. Os registros financeiros apresentados são descritos como processos operacionais no ambiente HubSpot, sem afirmar que constituem sistema contábil oficial ou integração bancária.
2. Os valores apresentados durante treinamentos são exemplos de demonstração e não são reproduzidos como resultado financeiro da clínica.
3. A existência de painel não comprova, por si só, a completude ou a conciliação dos dados.
4. Um workflow demonstrado não será considerado atualmente operacional sem conferência do status e do histórico de execução.
5. A automação de criação de todas as parcelas permaneceu sujeita a teste e limitações de licença na reunião de 09/10/2026.
6. A documentação não afirma aumento de receita, melhoria de fluxo de caixa ou redução de despesas sem dados comparativos e validação.

## 14. Privacidade e cuidados com informações financeiras

As evidências de processos financeiros podem conter dados pessoais, bancários e comerciais. Antes de publicar qualquer captura no GitHub:
- ocultar nomes e identificadores de pacientes;
- ocultar dados bancários, números de contas e informações de cartões;
- não divulgar valores individualizados de procedimentos, parcelas ou pagamentos;
- ocultar dados de fornecedores quando forem confidenciais;
- remover documentos fiscais, comprovantes, credenciais e links administrativos;
- utilizar dados fictícios ou registros completamente anonimizados sempre que possível.

## 15. Evidências relacionadas

As evidências autorizadas de processos financeiros deverão ser organizadas em:
- `evidencias/05-financeiro/contas-a-pagar/`;
- `evidencias/05-financeiro/contas-a-receber/`;
- `evidencias/05-financeiro/parcelamentos/`;
- `evidencias/06-relatorios-e-indicadores/relatorios/`.

Registros utilizados na elaboração deste documento:
- **05/08/2026:** sincronização com demonstração de registros financeiros;
- **06/08/2026:** treinamento com demonstração de parcelas e cenários de pagamento;
- **12/08/2026:** treinamento e revisão dos campos e painéis financeiros;
- **09/10/2026:** treinamento sobre pipelines, workflows e relatórios.

As gravações completas permanecem no ambiente autorizado. O GitHub deve conter somente capturas aprovadas e anonimizadas.

## 16. Síntese

O projeto documentou a organização dos processos de Contas a Pagar e Contas a Receber no ambiente HubSpot, incluindo registros de despesas, fornecedores, vencimentos, pagamentos, parcelas e previsão de recebimentos. Foram apresentados pipelines próprios, visualizações, workflows e painéis destinados a facilitar o acompanhamento mensal das entradas e saídas financeiras.

Os treinamentos de agosto demonstraram o cadastro individual de parcelas e a baixa automática por data prevista em um cenário de cartão de crédito. Também foram apresentados relatórios de valores a receber, recebidos, vencidos, despesas pagas, despesas em aberto e despesas por categoria.

As reuniões identificaram pontos de atenção na qualidade dos dados, especialmente o preenchimento do valor total e a associação do fornecedor. Em 09/10/2026, a criação automática de todas as parcelas ainda dependia de testes e estava sujeita a limitações da licença.

Assim, este documento registra as estruturas, orientações e funcionalidades apresentadas, distinguindo-as da conciliação financeira, do uso contínuo e da validação operacional completa, que exigem conferência adicional no ambiente e nos registros oficiais da clínica.