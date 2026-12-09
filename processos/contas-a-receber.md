# Processo de Contas a Receber

## 1. Finalidade

O processo de Contas a Receber foi apresentado para acompanhar valores que a clínica esperava receber, incluindo repasses de cartão e parcelas relacionadas a procedimentos ou protocolos.

No caso de cartão de crédito, o paciente podia já ter pago no atendimento, enquanto a clínica aguardava os repasses da operadora/adquirente em datas posteriores. Portanto, o registro não representava necessariamente uma nova cobrança ao paciente.

## 2. Diferença entre pagamento e recebimento

O processo precisa distinguir:

- **Pagamento do paciente:** valor pago pelo paciente no atendimento.
- **Valor a receber pela clínica:** parcela ou repasse ainda previsto para entrar na conta da clínica.
- **Valor recebido:** valor cuja entrada foi identificada e registrada.

Essa distinção é essencial para não confundir o pagamento da compra com a data em que o valor fica disponível para a clínica.

## 3. Cadastro individual das parcelas

Nos treinamentos de agosto, cada parcela foi demonstrada como um negócio separado no pipeline Contas a Receber.

O registro deveria:
- identificar o procedimento e o número da parcela;
- estar associado ao contato do paciente;
- estar associado ao procedimento ou protocolo de origem;
- conter valor da parcela;
- informar forma e condição de pagamento;
- informar conta ou destino de recebimento;
- registrar número da parcela;
- informar data prevista de recebimento;
- manter valor efetivamente recebido e data real de recebimento para o momento da baixa.

Exemplo ilustrativo de identificação: Procedimento — parcela 1 de 6.

## 4. Cenários de pagamento

Foram discutidos cenários com Pix, dinheiro, cartão de débito e cartão de crédito, incluindo pagamento à vista, parcelado, parcial ou com entrada seguida de parcelas.

Quando havia uma entrada já paga, a orientação era registrar a entrada e cadastrar apenas o saldo que ainda seria recebido. O valor e a data de cada parcela deveriam refletir a condição real acordada.

Na reunião de 05/08/2026, uma filtragem de negócios por cartão de crédito apresentou 55 registros que precisavam ter suas parcelas cadastradas. Esse número é histórico da tela apresentada naquela data e não corresponde ao volume atual.

## 5. Baixa automática de parcelas já cadastradas

Nos treinamentos de agosto, foi demonstrado um workflow para parcelas já cadastradas, em cenário de cartão de crédito. Quando chegava a data prevista, o fluxo apresentado:
- atualizava a situação para Recebido;
- copiava o valor da parcela para o campo de valor recebido;
- preenchia a data de recebimento/fechamento;
- movia o registro para a etapa correspondente.

A demonstração não comprova que o mesmo fluxo se aplique a todas as formas de pagamento ou a todos os registros atuais. A configuração e o histórico de execução devem ser conferidos.

## 6. Criação automática de parcelas — situação pendente

Na reunião de 09/10/2026, foi discutida a solicitação para que um procedimento ou protocolo parcelado gerasse automaticamente todos os negócios de parcelas no Contas a Receber.

A proposta dependia de campos como forma de pagamento, condição parcelada, quantidade de parcelas e valor da parcela. Foram relatadas limitações de licença para parcelamentos maiores e a necessidade de novos testes.

Não há comprovação suficiente de que a criação automática de todas as parcelas tenha sido concluída e publicada. O cadastro individual permaneceu como a rotina explicada à equipe.

É importante não confundir a criação de todos os registros com a baixa automática de uma parcela que já foi cadastrada.

## 7. Relatórios e visualizações

O painel Contas a Receber apresentado em 12/08/2026 incluía:
- total previsto para receber;
- total recebido;
- valores vencidos;
- evolução mensal;
- valores por forma de pagamento;
- valores por conta de destino;
- quantidade de parcelas por período ou número.

Em 09/10/2026 foram apresentadas duas visualizações para acompanhamento de parcelas por dia ou período do mês. A equipe informou que ainda começaria a utilizar regularmente a rotina.

## 8. Responsabilidades e validação

A equipe precisava conferir o procedimento de origem, verificar entradas já pagas, calcular o saldo a receber, cadastrar cada parcela e atualizar os dados quando o recebimento ocorresse.

As demonstrações comprovam a apresentação do processo e de uma baixa automática em cenário específico. Não comprovam conciliação bancária, integração com adquirentes ou conclusão da criação automática de todas as parcelas.

## 9. Privacidade

Não publicar nomes de pacientes, procedimentos associados a pessoas identificáveis, valores individualizados, números de conta, dados bancários ou comprovantes. Utilizar apenas registros de teste ou capturas anonimizadas.

## 10. Documentação relacionada

- [Controle financeiro](../documentacao/11-controle-financeiro.md)
- [CRM e processos comerciais](../documentacao/08-crm-e-processos-comerciais.md)
- [Automações e workflows](../documentacao/09-automacoes-e-workflows.md)
