# Processo de Contas a Pagar

## 1. Finalidade

O processo de Contas a Pagar foi apresentado para organizar despesas e obrigações financeiras da clínica, incluindo registros relacionados a fornecedores, serviços, impostos e outras categorias.

A estrutura foi demonstrada como um pipeline próprio no ambiente HubSpot utilizado pela clínica. Este registro descreve o processo apresentado e não caracteriza o ambiente como sistema contábil oficial nem comprova integração bancária.

## 2. Etapas e situações apresentadas

Na configuração discutida durante a implementação, foram apresentadas as seguintes situações:

| Situação | Significado operacional |
|---|---|
| Fatura em aberto | Obrigação registrada e ainda não paga |
| Vencida | Data de vencimento ultrapassada sem baixa registrada |
| Paga | Pagamento realizado e registrado |
| Cancelado | Obrigação cancelada |

A nomenclatura exata e as etapas atuais devem ser conferidas diretamente no pipeline.

## 3. Informações utilizadas no lançamento

Os campos demonstrados ou discutidos incluíam:
- descrição ou nome da despesa;
- categoria;
- fornecedor associado;
- valor total;
- data de vencimento;
- data do pagamento;
- forma e condição de pagamento;
- quantidade de parcelas, quando aplicável;
- conta ou estabelecimento relacionado ao pagamento;
- mês de referência;
- observações.

O fornecedor deve estar cadastrado como empresa no CRM antes de ser associado ao lançamento. Quando o registro não existir, o cadastro precisa ser realizado e conferido.

## 4. Valor total e qualidade dos dados

Na reunião de 12/08/2026, foram identificados lançamentos sem preenchimento da propriedade específica de valor total. Esses registros apareciam zerados ou incompletos nos relatórios, mesmo quando outros campos de descrição ou valor estavam preenchidos.

A orientação foi utilizar a propriedade correta de valor total e conferir os dados antes de considerar os relatórios como referência gerencial.

Também foram identificadas despesas sem associação ao fornecedor. A equipe recebeu orientação para localizar o cadastro empresarial correspondente e realizar a associação.

## 5. Despesas parceladas

Na reunião de 12/08/2026, foi discutida a necessidade de conferir o valor de cada parcela, especialmente quando havia taxas ou condições específicas de pagamento. Não se deve presumir que todas as parcelas sejam calculadas automaticamente a partir do valor total dividido pela quantidade.

O valor deve refletir a condição efetiva do pagamento e ser conferido pela equipe.

## 6. Automação demonstrada

Na reunião de 09/10/2026, foi apresentado um workflow na pasta Contas a Pagar, destinado a identificar faturas cuja data de vencimento tivesse passado e marcar o registro como vencido.

A transcrição não detalha todos os filtros e ações do workflow. A configuração atual e o histórico de execução devem ser conferidos antes de afirmar que o processo está ativo e funcionando em todos os casos.

## 7. Relatórios relacionados

O painel Contas a Pagar apresentado em 12/08/2026 incluía relatórios de:
- contas em aberto;
- contas pagas;
- valores vencidos;
- evolução mensal;
- despesas por categoria;
- despesas por mês de referência;
- listagem das contas cadastradas.

A consistência desses relatórios depende do preenchimento correto dos valores, datas, categorias e associações com fornecedores.

## 8. Responsabilidades e validação

A equipe precisa conferir a origem da despesa, cadastrar valor e vencimento, associar o fornecedor, atualizar a situação do pagamento e manter as observações necessárias.

A documentação comprova a apresentação do pipeline, os campos e o workflow de vencimento. Não comprova conciliação com extratos bancários, completude de todos os lançamentos ou adoção contínua pela equipe.

## 9. Privacidade

Não publicar nomes de fornecedores confidenciais, valores individualizados, documentos fiscais, dados bancários, comprovantes ou informações comerciais restritas. Capturas destinadas ao GitHub devem ser anonimizadas.

## 10. Documentação relacionada

- [Controle financeiro](../documentacao/11-controle-financeiro.md)
- [CRM e processos comerciais](../documentacao/08-crm-e-processos-comerciais.md)
- [Automações e workflows](../documentacao/09-automacoes-e-workflows.md)
