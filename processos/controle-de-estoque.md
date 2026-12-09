# Processo de Controle de Estoque

## 1. Contexto

O controle de estoque foi apresentado no ambiente utilizado pela clínica, com acesso demonstrado pelo caminho CRM > Stocks. A documentação registra os campos e os processos observados, sem afirmar que se trata de um módulo padrão nativo do HubSpot.

As principais sessões ocorreram em 11/08, 13/08 e 29/09/2026, com nova apresentação dos pipelines de Entrada e Saída em 09/10/2026.

## 2. Cadastro e identificação dos produtos

Os campos demonstrados incluíam:
- nome do produto ou item;
- SKU;
- apresentação;
- unidade/filial;
- estoque mínimo;
- local de armazenamento;
- data da movimentação.

O nome identifica o produto e a apresentação descreve sua forma ou acondicionamento, como caixa, frasco, ampola ou cartucho. A orientação foi evitar repetir o mesmo conteúdo nos dois campos quando representarem informações diferentes.

## 3. Tipos de movimentação

Foram apresentados os tipos:
- **Entrada:** produto recebido pela clínica;
- **Saída:** produto retirado ou consumido;
- **Ajuste:** correção do saldo após conferência;
- **Transferência:** movimentação entre unidades ou filiais, quando aplicável.

O tipo de movimentação é diferente do motivo que explica por que o movimento ocorreu.

## 4. Registro de entrada

A entrada demonstrada contemplava nome do produto, SKU, apresentação, quantidade recebida, unidade, data, estoque mínimo, lote, validade, local de armazenamento, motivo, fornecedor, número do documento, observações e, quando aplicável, custos e anexos.

Entre os motivos discutidos estavam compra, reposição, entrada inicial, devolução, transferência e ajuste de inventário.

O fornecedor deveria estar cadastrado e associado ao registro, permitindo identificar a origem do produto. O número do documento e os anexos podiam manter referência à nota fiscal ou a outros documentos da compra.

## 5. Registro de saída

A saída utilizava nome do produto, SKU, apresentação, quantidade retirada, unidade, data, estoque mínimo, lote, validade, local de armazenamento, motivo e observações.

Entre os motivos discutidos estavam consumo interno, uso em procedimento, devolução, avaria, perda e vencimento.

A quantidade da saída deveria ser informada como número positivo. O sistema aplicava o impacto negativo ao saldo conforme o tipo de movimentação.

## 6. Saldo e regras de conferência

A lógica apresentada foi:
- entradas aumentam o saldo;
- saídas reduzem o saldo;
- o saldo consolidado é consultado nos relatórios/painéis;
- não se deve digitar o saldo manualmente;
- entrada e saída devem ser registradas separadamente.

No exercício de 29/09/2026, foi lançada uma entrada de 20 unidades e uma saída de 10, e o painel apresentou saldo de 10 unidades. Esse é um exemplo de treinamento, não o inventário físico da clínica.

## 7. Estoque mínimo, status, lote e validade

O estoque mínimo foi apresentado como referência definida por produto. Foram demonstrados estados de acompanhamento Disponível, Estoque baixo, Sem estoque e Inativo. Os limites exatos e as regras vigentes precisam ser conferidos na configuração atual.

Os registros de movimentação incluíam lote e validade. Também foi demonstrado relatório de produtos próximos do vencimento nos próximos 90 dias. A apresentação do relatório não comprova a existência de alertas automáticos por mensagem.

## 8. Pipelines de Entrada e Saída

Foram apresentados dois pipelines separados:
- Entrada: etapas Entrada registrada e Entrada concluída;
- Saída: etapas Saída registrada e Saída concluída.

A etapa do pipeline identifica o estado do lançamento. O tipo de movimentação identifica se o movimento é entrada, saída, ajuste ou transferência. O saldo é o resultado calculado e é consultado no painel.

## 9. Relatórios e responsabilidade

Os painéis demonstrados incluíam saldo por produto, entradas e saídas por período, consumo, lotes, validades, controle dos próximos 90 dias e relação com o estoque mínimo.

A clínica solicitou identificar a pessoa responsável por cada movimentação e foi discutida a necessidade de acesso próprio e treinamento da pessoa responsável pelo estoque. As gravações consultadas não comprovam que um campo específico de responsável tenha sido implantado ou que o acesso individual tenha sido concluído.

O treinamento prático específico ocorreu em 29/09/2026. A sessão comprova exercício acompanhado, não conciliação integral com a contagem física.

## 10. Documentação relacionada

- [Controle de estoque — documentação acadêmica](../documentacao/10-controle-de-estoque.md)
- [Treinamentos e capacitação](../documentacao/13-treinamentos-e-capacitacao.md)
- [Relatórios e indicadores](../documentacao/12-relatorios-e-indicadores.md)
