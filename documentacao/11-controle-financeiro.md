# 11 — Controle Financeiro

## 1. Objetivo

Este documento consolida os processos de Contas a Pagar e Contas a Receber apresentados e organizados no ambiente HubSpot utilizado pela Clínica Dra. Luiza Lopes.

A documentação descreve:
- registro de despesas e compromissos financeiros;
- associação de fornecedores;
- valores totais, vencimentos e pagamentos;
- registro de recebimentos e parcelas;
- diferença entre pagamento realizado pelo paciente e repasse recebido pela clínica;
- automações de vencimento e baixa de recebimentos;
- painéis e relatórios financeiros;
- pontos de inconsistência e validação identificados nas reuniões.

O objetivo foi apoiar a organização das informações financeiras operacionais da clínica e facilitar a consulta dos valores previstos para pagamento, dos pagamentos registrados e dos valores a receber.

Este documento não caracteriza a implantação de um sistema contábil ou bancário, não comprova integração com bancos ou adquirentes e não substitui os controles oficiais da clínica. Registra os processos e recursos demonstrados no ambiente HubSpot conforme as evidências disponíveis.

## 2. Contexto e registros de referência

As atividades financeiras foram demonstradas em reuniões e treinamentos realizados entre agosto e outubro de 2026.

| Data | Registro | Conteúdo financeiro documentado |
|---|---|---|
| 05/08/2026 | [Sync] Dra Luiza & Hal Company | Revisão de cenários de pagamento, procedimentos com cartão e necessidade de cadastrar parcelas no Contas a Receber |
| 06/08/2026 | Treinamento HubSpot | Demonstração do cadastro de parcelas e da baixa automática por data prevista em cenário de cartão |
| 12/08/2026 | [Treinamento + Encerramento de Projeto] Dra Luiza & Hal Company | Revisão dos campos financeiros, associação de fornecedores, pagamentos, painéis de Contas a Pagar e Contas a Receber e Visão Financeira |
| 09/10/2026 | [Treinamento Receitas Médicas] Dra Luiza & Hal Company | Apresentação dos pipelines financeiros, visualizações de parcelas, workflows e limitações para criação automática de parcelas |

Os registros demonstram estruturas, orientações e exemplos de treinamento. Os dados individualizados de pacientes, fornecedores, contas, valores, parcelas e instituições financeiras não são reproduzidos neste repositório.

## 3. Estrutura dos processos financeiros

Na reunião de 09/10/2026 foram apresentados dois pipelines específicos:

- **Contas a Pagar:** organizar despesas e compromissos financeiros da clínica, incluindo obrigações com fornecedores e faturas.
- **Contas a Receber:** acompanhar valores que a clínica ainda esperava receber, incluindo parcelas relacionadas a procedimentos e protocolos.

Esses pipelines eram estruturados como negócios no CRM e utilizavam propriedades, associações e workflows.

A separação permitia distinguir:
1. o valor cobrado ou pago pelo paciente;
2. a despesa que a clínica precisava pagar;
3. o valor que a clínica ainda aguardava receber;
4. a entrada efetiva do valor no fluxo financeiro da clínica.

A documentação não presume integração bancária, conciliação automática com adquirentes ou substituição do sistema contábil da clínica.

## 4. Contas a Pagar

### 4.1 Finalidade e registro

O pipeline Contas a Pagar foi apresentado para registrar despesas e compromissos financeiros da clínica. Os treinamentos abordaram lançamentos relacionados a fornecedores, impostos, serviços e outras categorias de despesas.

Na configuração discutida em julho, foram apresentadas situações como:

| Situação apresentada | Finalidade |
|---|---|
| Fatura em aberto | Obrigação cadastrada e ainda não paga |
| Vencida | Fatura cujo prazo passou sem baixa do pagamento |
| Paga | Pagamento realizado e registrado |
| Cancelado | Obrigação cancelada |

Na reunião de 09/10/2026, o processo financeiro já aparecia separado em um pipeline denominado Contas a Pagar.

A nomenclatura e as etapas atuais devem ser conferidas no ambiente vigente, pois os registros representam a configuração demonstrada nas reuniões.

### 4.2 Campos e informações de controle

As reuniões demonstraram ou discutiram informações como:
- nome ou descrição da despesa;
- categoria da despesa;
- fornecedor associado;
- valor total;
- data de vencimento;
- data do pagamento;
- forma e condição de pagamento;
- quantidade de parcelas, quando aplicável;
- conta ou estabelecimento relacionado ao pagamento;
- mês de referência;
- observações.

O preenchimento correto desses campos era necessário para que os registros fossem consultados nos painéis e relatórios.

### 4.3 Valor total: inconsistência identificada

Na reunião de 12/08/2026, foi identificada uma dificuldade na geração dos relatórios de Contas a Pagar.

Alguns registros apresentavam a descrição da despesa e a data de vencimento, mas estavam sem o valor total preenchido na propriedade utilizada pelo painel. Por esse motivo, os valores apareciam zerados ou não eram refletidos como esperado no relatório.

Durante o encontro, foi explicado que preencher apenas um campo de valor associado ao título ou à descrição não substituía o preenchimento da propriedade específica de valor total. A equipe reconheceu que havia deixado esse campo sem preenchimento em alguns lançamentos.

A orientação foi conferir e completar o valor total no campo correto, além da data de pagamento e das demais informações necessárias.

### 4.4 Associação do fornecedor

A associação da fatura à empresa fornecedora foi identificada como outro ponto importante para a qualidade dos relatórios.

Na reunião de 12/08/2026, foram revisados registros em que o fornecedor ainda não estava associado. A orientação foi localizar a empresa correspondente no cadastro e associá-la à despesa. Quando a empresa ainda não existisse no CRM, seria necessário cadastrá-la antes de realizar o vínculo.

A associação permite consultar despesas por fornecedor e manter a identificação da origem da obrigação.

### 4.5 Despesas parceladas e valor de parcela

Na reunião de 12/08/2026, foi discutido se o valor de cada parcela das despesas deveria ser calculado automaticamente a partir do total e da quantidade de parcelas.

A clínica explicou que algumas despesas poderiam ser pagas por cartão e incluir taxas ou condições específicas do estabelecimento/fornecedor. Para evitar que o cálculo automático gerasse valores incompatíveis com a cobrança real, foi orientado manter o valor da parcela como informação a conferir e preencher manualmente no cenário apresentado.

Portanto, não se afirma que o valor das parcelas de todas as contas a pagar era calculado automaticamente. A equipe deveria registrar o valor correspondente à condição real do pagamento.

### 4.6 Relatórios de Contas a Pagar

Os relatórios demonstrados incluíam:
- total de contas em aberto;
- total de contas pagas;
- valores vencidos;
- evolução mensal dos pagamentos;
- despesas por categoria;
- despesas por mês de referência;
- listagem das contas registradas.

A reunião de 12/08/2026 destacou que os valores só eram refletidos corretamente quando o campo total, a categoria, o vencimento e a associação do fornecedor estavam preenchidos de forma adequada.

## 5. Contas a Receber

### 5.1 Finalidade

O pipeline Contas a Receber foi apresentado para acompanhar valores que a clínica aguardava receber, especialmente repasses de pagamentos parcelados e valores previstos relacionados a procedimentos ou protocolos.

No caso de cartão de crédito, o paciente podia já ter realizado o pagamento no momento do atendimento, enquanto a clínica receberia os repasses da operadora/adquirente em datas posteriores.

Assim, o registro de Contas a Receber não representava necessariamente uma nova cobrança ao paciente. Ele permitia acompanhar quando o valor pago pelo paciente deveria entrar no fluxo financeiro da clínica.

### 5.2 Diferença entre pagamento do paciente e recebimento da clínica

Os treinamentos enfatizaram a diferença entre:
- **Pagamento efetuado pelo paciente:** valor cobrado e pago no atendimento, conforme a forma de pagamento registrada no procedimento ou protocolo.
- **Valor a receber pela clínica:** repasse ou parcela que ainda estava previsto para entrar na conta da clínica.
- **Valor recebido:** valor cuja entrada foi identificada e registrada no controle financeiro.

Essa distinção era especialmente relevante para cartão de crédito parcelado. O paciente podia ter pago a compra, mas a clínica ainda aguardava o recebimento de cada parcela segundo o calendário da operadora.

### 5.3 Cadastro individual das parcelas

Nos treinamentos de agosto, foi demonstrado que cada parcela era cadastrada como um negócio separado no pipeline Contas a Receber.

O nome do registro deveria permitir identificar o procedimento e a posição da parcela no parcelamento. Foi utilizado como padrão um formato semelhante a:
- nome do procedimento;
- identificação da parcela;
- total de parcelas.

Exemplo ilustrativo: “Procedimento — parcela 1 de 6”.

Cada parcela deveria ser associada ao paciente e ao procedimento ou protocolo de origem. Não era necessário repetir o nome do paciente no título quando o registro já estivesse corretamente associado ao contato.

### 5.4 Campos demonstrados

As informações apresentadas para cada parcela incluíam:
- nome da parcela;
- paciente associado;
- procedimento ou protocolo de origem;
- valor da parcela;
- status do recebimento;
- conta corrente ou destino do recebimento;
- forma de pagamento;
- condição de pagamento;
- número da parcela;
- data prevista para recebimento;
- data efetiva do recebimento;
- valor efetivamente recebido.

Nos exemplos de cadastro, o status inicial era definido como A Receber. O valor recebido e a data efetiva de recebimento permaneciam em branco até a baixa, conforme a lógica demonstrada.

### 5.5 Formas e condições de pagamento

Os treinamentos abordaram cenários de pagamento por:
- Pix;
- dinheiro;
- cartão de débito;
- cartão de crédito.

Também foram discutidos cenários:
- pagamento à vista;
- pagamento parcelado no cartão;
- pagamento parcial;
- entrada seguida de parcelas;
- parcelamento direto com a clínica por Pix ou dinheiro.

Na reunião de 05/08/2026, foram realizados exercícios para preencher cenários de Pix, cartão de crédito e pagamento com entrada mais parcelas. O objetivo era conferir se a equipe diferenciava o valor total do procedimento, a entrada já paga e o saldo que ainda seria recebido.

Na reunião de 12/08/2026, foi discutido um exemplo de pagamento parcial por Pix. A equipe revisou a quantidade de parcelas restantes após uma entrada já recebida. Esse exemplo demonstrou a importância de registrar apenas o saldo efetivamente pendente, sem contar novamente a parcela já paga.

Os valores utilizados nessas demonstrações são exemplos de treinamento e não são reproduzidos como valores reais de pacientes.

### 5.6 Volume de registros que exigia cadastro de parcelas

Na reunião de 05/08/2026, foi aplicada uma filtragem dos negócios pela forma de pagamento Cartão de Crédito. A tela apresentou 55 negócios nessa condição, e foi explicado que as parcelas correspondentes precisariam ser registradas no pipeline Contas a Receber.

Esse número representa a visualização histórica daquela reunião, não a quantidade atual de procedimentos parcelados ou de parcelas em aberto.

A atividade também ilustra que o cadastro das parcelas era um trabalho operacional manual, realizado a partir dos registros de procedimentos ou protocolos.

## 6. Parcelamentos e previsão de recebimentos

### 6.1 Parcelas de cartão de crédito

Nos treinamentos de 05/08, 06/08 e 12/08/2026, foi demonstrado o acompanhamento de parcelas de vendas realizadas no cartão de crédito.

A equipe deveria:
1. conferir o procedimento ou protocolo e sua condição de pagamento;
2. verificar se houve entrada ou pagamento parcial;
3. calcular o saldo efetivamente parcelado;
4. criar um negócio por parcela no Contas a Receber;
5. associar cada parcela ao contato e ao negócio de origem;
6. informar o valor da parcela e o número correspondente;
7. definir a data prevista para o repasse;
8. manter o valor efetivamente recebido e a data de baixa em branco até o recebimento.

Nos exemplos, a data prevista de repasse do cartão foi apresentada como aproximadamente 30 dias após a transação. O prazo real dependia da condição e do calendário de recebimento utilizado pela clínica.

### 6.2 Parcelas de Pix ou dinheiro

Também foram apresentados cenários de recebimentos parcelados diretamente pela clínica, por Pix ou dinheiro.

Quando havia uma entrada já paga, a equipe precisava registrar essa entrada no procedimento e cadastrar no Contas a Receber somente as parcelas que ainda faltavam receber.

A data prevista deveria corresponder ao pagamento esperado do cliente. O valor da parcela deveria representar o valor que ainda seria recebido, sem confundir o total do procedimento com o saldo parcelado.

### 6.3 Criação automática de parcelas: limitação identificada

Na reunião de 09/10/2026, a clínica solicitou que o registro de um procedimento ou protocolo parcelado gerasse automaticamente todos os negócios correspondentes às parcelas no pipeline Contas a Receber.

Foi discutida uma alternativa baseada em condições como:
- forma de pagamento;
- condição de pagamento parcelado;
- quantidade de parcelas;
- valor da parcela.

O responsável explicou que a criação automática dependeria de todos esses campos estarem preenchidos corretamente e de condições específicas, para evitar a geração indevida de negócios.

A gravação registra uma limitação da licença para parcelamentos maiores, especialmente situações de oito, nove ou dez vezes. O responsável informou que faria testes adicionais; a reunião não comprova que a criação automática de todas as parcelas tenha sido concluída e publicada.

Em 05/08/2026, também foi discutido o risco de manter a criação automática de parcelas ativada, pois os testes realizados poderiam gerar negócios e atualizar propriedades financeiras de maneira confusa ou incorreta. Naquele momento, a orientação foi manter o cadastro das parcelas manual e utilizar a automação para a baixa dos registros já cadastrados.

Portanto, devem ser diferenciados dois processos:
- **Criação de todas as parcelas:** solicitada, testada e sujeita a limitações; conclusão não comprovada.
- **Baixa de uma parcela já cadastrada:** automação demonstrada para atualizar o recebimento quando a data prevista chegasse.

### 6.4 Visualizações de parcelas

Na reunião de 09/10/2026, foram apresentadas duas visualizações destinadas a filtrar registros parcelados por dia ou período do mês.

A equipe informou que ainda começaria a utilizar regularmente a rotina de lançamentos. Assim, a reunião comprova a apresentação das visualizações, não o uso contínuo posterior.

## 7. Workflows financeiros apresentados

### 7.1 Contas a Pagar — marcar faturas vencidas

Na reunião de 09/10/2026, foi apresentado um workflow na pasta Contas a Pagar, identificado como fluxo para marcar faturas vencidas.

A finalidade explicada era identificar obrigações cuja data de vencimento tivesse passado e atualizar a situação correspondente no processo.

A transcrição não detalha todos os filtros, propriedades e ações técnicas do fluxo. Esses elementos devem ser conferidos na configuração atual.

### 7.2 Contas a Receber — liquidar pagamentos de vendas

Na mesma reunião, foi apresentado um workflow na pasta Contas a Receber, descrito como responsável por liquidar pagamentos de vendas.

A reunião distinguiu esse fluxo da automação que marcava faturas vencidas no Contas a Pagar. Não foram detalhados todos os critérios e campos técnicos desse workflow; portanto, não se afirma que ele realize automaticamente a baixa de qualquer tipo de recebimento sem conferência da configuração atual.

### 7.3 Baixa automática de parcelas já cadastradas

Nos treinamentos de agosto, foi demonstrado um workflow associado às parcelas que já haviam sido cadastradas no Contas a Receber.

Quando a data prevista de recebimento chegava, a automação apresentada:
- identificava a data prevista;
- atualizava o status da parcela para Recebido;
- copiava o valor da parcela para o campo de valor recebido;
- preenchia a data de fechamento/recebimento;
- movia o registro para a etapa correspondente a Recebido.

O comportamento foi demonstrado em cenário de cartão de crédito. A gravação não comprova que o mesmo fluxo se aplicava a todas as formas de pagamento ou a todos os registros atuais.

### 7.4 Distinção entre os workflows

Na demonstração de 09/10/2026, houve uma correção verbal para diferenciar o fluxo de Contas a Pagar, que marcava faturas vencidas, do fluxo de Contas a Receber, relacionado à liquidação de pagamentos de vendas. Também foi esclarecido que esse último fluxo não era a automação de criação de parcelas.

Por isso, a documentação não reúne essas ações sob um único workflow genérico de parcelamento.

## 8. Painéis e relatórios financeiros

### 8.1 Painel de Contas a Receber

Na reunião de 12/08/2026 foi apresentado um painel específico para acompanhar Contas a Receber.

Entre as informações demonstradas estavam:
- total previsto para receber no mês;
- total efetivamente recebido;
- valores vencidos;
- evolução dos recebimentos por mês;
- valores recebidos por forma de pagamento;
- valores recebidos por conta corrente;
- quantidade de parcelas por período ou número da parcela.

A reunião mostrou que os filtros por conta corrente permitiam separar os recebimentos conforme a conta de destino configurada no registro.

O objetivo apresentado era facilitar o fechamento mensal, permitindo consultar quanto havia para receber e quanto já havia sido registrado como recebido.

### 8.2 Painel de Contas a Pagar

O painel de Contas a Pagar apresentou relatórios de:
- total de contas em aberto no mês;
- total de contas pagas;
- valores vencidos;
- evolução mensal das despesas;
- despesas por categoria;
- despesas por mês de referência;
- listagem das contas registradas.

A reunião destacou que o valor total, a data e a associação do fornecedor precisavam estar corretos para que os valores fossem refletidos nos relatórios.

### 8.3 Visão Financeira

Na reunião de 12/08/2026 foi apresentado um terceiro painel, denominado **Visão Financeira**, planejado para reunir os principais indicadores de Contas a Pagar e Contas a Receber.

Foram mencionados relatórios como saídas mensais efetivamente pagas e visão consolidada das entradas e saídas financeiras.

A transcrição registra que a configuração desse painel ainda estava em ajuste durante o encontro. Portanto, a disponibilidade e a composição finais precisam ser confirmadas no ambiente atual.

## 9. Qualidade dos dados e consistência dos relatórios

As reuniões identificaram que o funcionamento dos relatórios dependia diretamente do preenchimento correto das propriedades financeiras.

Em 12/08/2026:
- foi identificado que o campo específico de valor total não estava preenchido em alguns registros de Contas a Pagar;
- a ausência desse valor fazia com que os relatórios apresentassem resultados zerados ou incompletos;
- também foram identificadas faturas sem associação ao fornecedor;
- a equipe foi orientada a revisar esses campos e atualizar os registros.

Em 09/10/2026, durante a consulta dos relatórios, foi observada uma inconsistência em uma visualização de recebimentos. A equipe realizou conferência adicional e foi mencionado que o relatório seria revisado.

Essas ocorrências demonstram que a existência de painéis não garantia, por si só, a consistência dos dados. O resultado dependia do preenchimento de valores, datas, categorias, forma de pagamento, conta de destino e associações.

## 10. Treinamentos e orientação da equipe

Os treinamentos financeiros incluíram:
- demonstração de Contas a Pagar e Contas a Receber;
- orientação sobre fornecedores, valores totais e vencimentos;
- diferenciação entre valor pago pelo paciente e valor recebido pela clínica;
- cadastro individual de parcelas;
- preenchimento de cenários de Pix, dinheiro e cartão;
- tratamento de pagamentos parciais e entradas;
- consulta de visualizações de parcelas;
- apresentação dos painéis e filtros financeiros;
- explicação de workflows de vencimento e liquidação;
- identificação de campos incompletos que afetavam os relatórios.

Em 12/08/2026, também foi mencionada a atualização de uma matriz de preenchimento com capturas de tela de Contas a Pagar, Contas a Receber, Procedimentos e Protocolos. A finalidade era orientar a equipe sobre os campos a preencher em cada condição de pagamento.

A realização dos treinamentos não comprova, por si só, a adoção contínua do processo pela equipe nem a conciliação com extratos bancários, comprovantes ou documentos contábeis.

## 11. Cronologia das atividades financeiras

| Data | Atividade | O que o registro demonstra |
|---|---|---|
| 05/08/2026 | Revisão prática de condições de pagamento | Exercícios de Pix, cartão, entrada mais parcelas e referência a 55 negócios com cartão que precisavam de cadastro de parcelas |
| 06/08/2026 | Treinamento de parcelas e recebimentos | Cadastro de parcelas individuais e demonstração da baixa automática por data prevista |
| 12/08/2026 | Revisão dos campos e painéis | Correção de orientação sobre valor total e fornecedor, cenários de pagamento parcial, painéis de Contas a Pagar, Contas a Receber e Visão Financeira |
| 09/10/2026 | Treinamento de pipelines e automações | Apresentação dos pipelines Contas a Pagar e Contas a Receber, duas visualizações de parcelas, workflows e limitação na criação automática das parcelas |

As datas indicam os encontros em que os temas foram registrados. Não são necessariamente as datas em que cada propriedade, painel ou workflow foi criado.

## 12. Situação das funcionalidades documentadas

| Item | O que os registros permitem afirmar | Ponto de validação |
|---|---|---|
| Pipeline de Contas a Pagar | Estrutura, campos e relatórios foram apresentados | Conferir cadastros, valores e fornecedores atuais |
| Pipeline de Contas a Receber | Estrutura, parcelas e relatórios foram demonstrados | Conferir registros e recebimentos atuais |
| Preenchimento de valor total | Necessidade do campo específico foi identificada e orientada | Verificar se os registros históricos foram corrigidos |
| Associação de fornecedores | Campo e sua importância foram demonstrados | Confirmar consistência dos vínculos |
| Cadastro individual de parcelas | Procedimento foi demonstrado e utilizado em exercícios | Conferir completude dos lançamentos reais |
| 55 negócios com cartão | Quantidade apareceu em uma filtragem em 05/08/2026 | Não tratar como quantidade atual |
| Baixa automática por data | Workflow apresentado em cenário de cartão já cadastrado | Validar histórico de execução e meios abrangidos |
| Faturas vencidas | Workflow apresentado em 09/10/2026 | Conferir gatilho, filtros e ações atuais |
| Liquidação de pagamentos de vendas | Workflow apresentado em 09/10/2026 | Conferir o que efetivamente atualiza |
| Painel de Contas a Receber | Relatórios mensais, por forma de pagamento e por conta apresentados | Conferir filtros, dados e atualidade dos valores |
| Painel de Contas a Pagar | Relatórios de abertos, pagos, vencidos e categorias apresentados | Conferir preenchimento e consistência |
| Visão Financeira | Painel consolidado apresentado como em ajuste | Confirmar configuração e disponibilidade atual |
| Criação automática de todas as parcelas | Solicitação discutida, com limitações para parcelamentos maiores | Confirmar se houve implementação posterior |
| Conciliação bancária | Não comprovada nas gravações consultadas | Não afirmar integração ou conciliação automática |

## 13. Limites da documentação

Para evitar interpretações incorretas, este documento observa os seguintes limites:

1. Os registros financeiros são descritos como processos operacionais no ambiente HubSpot, sem afirmar que constituem sistema contábil oficial ou integração bancária.
2. Os valores apresentados durante treinamentos são exemplos de demonstração e não são reproduzidos como resultados financeiros da clínica.
3. A existência de painel não comprova, por si só, a completude ou conciliação dos dados.
4. Um workflow demonstrado não será considerado atualmente operacional sem conferência do status e do histórico de execução.
5. A criação automática de todas as parcelas permaneceu sujeita a testes e limitações de licença na reunião de 09/10/2026.
6. A baixa automática de parcelas já cadastradas é diferente da criação automática das parcelas.
7. A documentação não afirma aumento de receita, melhoria do fluxo de caixa ou redução de despesas sem dados comparativos e validação.
8. As informações financeiras individuais dos pacientes e da clínica não devem ser publicadas.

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
- evidencias/05-financeiro/contas-a-pagar/;
- evidencias/05-financeiro/contas-a-receber/;
- evidencias/05-financeiro/parcelamentos/;
- evidencias/06-relatorios-e-indicadores/relatorios/.

Registros utilizados na elaboração deste documento:
- **05/08/2026 — [Sync] Dra Luiza & Hal Company:** revisão dos cenários de pagamento e demonstração da necessidade de cadastrar parcelas no Contas a Receber.
- **06/08/2026 — [Treinamento] Dra Luiza Lopes & Hal Company:** demonstração de cadastro individual e baixa automática de parcelas já cadastradas.
- **12/08/2026 — [Treinamento + Encerramento de Projeto] Dra Luiza & Hal Company:** revisão de campos, fornecedores, valores totais e painéis financeiros.
- **09/10/2026 — [Treinamento Receitas Médicas] Dra Luiza & Hal Company:** apresentação dos pipelines financeiros, visualizações e limitações da automação de parcelas.

As gravações completas permanecem no ambiente autorizado de Teams/SharePoint. O GitHub deve conter somente capturas aprovadas e anonimizadas.

## 16. Documentação técnica relacionada

| Documento | Conteúdo |
|---|---|
| solucoes/sales-hub-starter/pipelines.md | Estrutura dos pipelines, campos, parcelas e visualizações |
| solucoes/sales-hub-starter/automacoes.md | Workflows de vencimento, liquidação e baixa |
| solucoes/sales-hub-starter/crm-e-contatos.md | Cadastro e associação de fornecedores e empresas |
| documentacao/08-crm-e-processos-comerciais.md | Visão acadêmica do CRM e dos processos comerciais |
| documentacao/09-automacoes-e-workflows.md | Inventário geral de automações |
| documentacao/12-relatorios-e-indicadores.md | Painéis e relatórios financeiros |

## 17. Síntese

O projeto documentou a organização dos processos de Contas a Pagar e Contas a Receber no ambiente HubSpot, incluindo registros de despesas, fornecedores, vencimentos, pagamentos, parcelas e previsão de recebimentos. Foram apresentados pipelines próprios, visualizações, workflows e painéis destinados a facilitar o acompanhamento mensal das entradas e saídas financeiras.

Os treinamentos de agosto demonstraram o cadastro individual de parcelas e a baixa automática por data prevista em um cenário de cartão de crédito. A reunião de 05/08/2026 também mostrou a necessidade operacional de cadastrar as parcelas de negócios pagos no cartão; a filtragem aberta durante o encontro apresentava 55 negócios nessa condição.

As reuniões de 12/08/2026 identificaram pontos de atenção na qualidade dos dados, especialmente o preenchimento do valor total e a associação do fornecedor. Também foram demonstrados painéis de Contas a Pagar, Contas a Receber e uma Visão Financeira que ainda estava em ajuste naquele momento.

Em 09/10/2026, foram apresentados workflows de faturas vencidas e liquidação de pagamentos de vendas, bem como duas visualizações para acompanhamento de parcelas. A criação automática de todas as parcelas continuava sujeita a testes e limitações de licença, especialmente em parcelamentos maiores.

Assim, este documento registra as estruturas, orientações e funcionalidades demonstradas, distinguindo-as da conciliação financeira, do uso contínuo e da validação operacional completa, que exigem conferência adicional no ambiente e nos registros oficiais da clínica.