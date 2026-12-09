# 10 — Controle de Estoque

## 1. Objetivo

Documentar a estrutura de controle de estoque apresentada à Clínica Dra. Luiza Lopes, incluindo cadastro de produtos, movimentações de entrada e saída, rastreabilidade, saldo consolidado e acompanhamento por relatórios.

O processo foi demonstrado no ambiente utilizado pela clínica, acessado pelo menu **CRM > Stocks**, conforme a gravação do treinamento de 29/09/2026.

Este documento descreve o funcionamento apresentado durante o treinamento. Não representa uma auditoria do estoque físico nem confirma a exatidão dos saldos atuais.

## 2. Contexto e evidências

O controle de estoque foi abordado em reuniões de agosto e em treinamentos específicos de 29/09/2026.

A principal evidência detalhada é a gravação **“[Treinamento] Controle de estoque 29_09”**, realizada em 29 de setembro de 2026, com duração aproximada de 44 minutos. Nela, o processo foi apresentado e a participante realizou um exercício prático de lançamento de entrada e saída.

A gravação de 13/08/2026 também mostra a seção Estoque no CRM e campos relacionados a produtos, como nome, SKU, apresentação, quantidade, estoque e fornecedor.

No treinamento de 29/09, o acesso foi identificado explicitamente como **CRM > Stocks** no ambiente HubSpot utilizado pela clínica. A documentação não presume que se trate de um módulo padrão nativo do HubSpot: registra a seção e os campos observados no ambiente configurado para o projeto.

## 3. Organização do processo

O processo foi apresentado em três etapas:

1. **Entrada:** registrar produtos recebidos pela clínica.
2. **Saída:** registrar produtos retirados ou consumidos.
3. **Consulta do saldo:** acompanhar o resultado acumulado das movimentações por meio dos relatórios/painéis de estoque.

Cada registro representa uma movimentação. O saldo é resultado das entradas e saídas registradas, e não um valor que deve ser digitado manualmente.

## 4. Cadastro e identificação dos produtos

Durante o treinamento, foram apresentados campos utilizados para identificar os produtos e organizar os registros.

| Campo | Finalidade apresentada |
|---|---|
| Nome do produto | Identificar o item, por exemplo, luvas, algodão, enzima ou toxina |
| SKU | Código de identificação do produto, que pode ser conferido na nota fiscal ou embalagem |
| Apresentação | Identificar a forma de apresentação do item, como descartável, caixa, frasco ou ampola |
| Unidade/filial | Identificar a unidade à qual a movimentação está associada |
| Estoque mínimo | Definir a quantidade de referência para acompanhamento da necessidade de reposição |
| Local de armazenamento | Indicar onde o produto fica armazenado |
| Fornecedor | Associar o produto à empresa fornecedora |

O treinamento reforçou a importância de utilizar o nome do produto de forma clara e consistente, evitando confundir o nome de um procedimento com o nome do insumo utilizado.

## 5. Registro de entrada

A entrada deve ser registrada quando o produto é recebido pela clínica, após a compra e entrega pelo fornecedor.

O treinamento demonstrou os seguintes dados:

- produto e SKU;
- apresentação;
- quantidade recebida;
- tipo de movimentação como Entrada;
- unidade/filial;
- data da movimentação;
- estoque mínimo;
- número do lote;
- data de validade;
- local de armazenamento;
- motivo da entrada;
- número do documento, como referência à nota fiscal;
- observações;
- custo unitário e custo total, quando aplicáveis;
- fornecedor associado.

### 5.1 Motivos de entrada

Foram apresentados motivos como:
- entrada inicial;
- compra/reposição de estoque;
- devolução;
- transferência de outra unidade;
- ajuste de inventário.

A escolha deve refletir o motivo real da movimentação. O treinamento explicou, por exemplo, que o ajuste de inventário pode ser utilizado quando a equipe estiver realizando conferência ou auditoria do estoque.

### 5.2 Exemplo demonstrado

No exercício, foi utilizado um exemplo de recebimento de 20 unidades de luvas. O registro foi preenchido com identificação do produto, quantidade, SKU ilustrativo, apresentação, lote, validade, local de armazenamento e fornecedor.

Os valores e códigos usados durante o exercício são exemplos de treinamento e não devem ser interpretados como dados reais de compras ou do inventário da clínica.

## 6. Registro de saída

A saída deve ser registrada quando um produto é retirado do estoque para utilização ou por outro motivo que reduza a quantidade disponível.

O treinamento demonstrou o preenchimento dos dados do produto, SKU, apresentação, quantidade retirada, tipo de movimentação como Saída, unidade/filial, data, estoque mínimo, lote, validade, local de armazenamento e motivo da saída.

### 6.1 Motivos de saída

Foram mencionadas opções como:
- consumo interno;
- devolução ao fornecedor;
- avaria;
- vencimento.

No exemplo prático, a saída de 10 unidades foi registrada como consumo interno para procedimentos.

A equipe foi orientada a registrar a quantidade retirada como número positivo, deixando o sistema calcular o impacto negativo da movimentação. Não se deve digitar manualmente uma quantidade negativa.

## 7. Cálculo do saldo consolidado

O sistema foi apresentado como responsável por calcular automaticamente o impacto de cada movimentação.

Exemplo utilizado no treinamento:

| Movimentação | Quantidade | Impacto no saldo |
|---|---:|---:|
| Entrada | 20 | +20 |
| Saída | 10 | -10 |
| Saldo resultante | — | 10 |

O saldo é obtido pela soma das entradas e saídas registradas para o produto.

A equipe foi orientada a:
- não digitar o saldo manualmente;
- não inserir quantidade negativa na saída;
- não misturar entrada e saída no mesmo registro;
- conferir lote e validade antes de salvar a movimentação.

## 8. Estoque mínimo

O estoque mínimo foi apresentado como uma referência definida para cada produto. Ele permite identificar quando a quantidade disponível está abaixo do nível considerado necessário pela clínica e quando pode ser necessário providenciar uma reposição.

No treinamento, foi utilizado o exemplo de estoque mínimo de 5 unidades para luvas. Também foi discutida a possibilidade de definir quantidades diferentes conforme o produto, como no exemplo de toxina.

O valor do estoque mínimo deve ser definido pela clínica conforme seu consumo e sua necessidade operacional. Os números citados na demonstração não representam uma recomendação universal nem comprovam os parâmetros atuais de todos os produtos.

## 9. Rastreabilidade, lote e validade

A rastreabilidade foi destacada como parte importante do controle, especialmente para identificar a origem de um produto e permitir a conferência em caso de defeito, avaria ou vencimento.

Os campos demonstrados incluíram:
- número do lote;
- data de validade;
- fornecedor;
- documento relacionado à entrada;
- local de armazenamento.

A orientação foi conferir as informações na embalagem e na documentação do produto antes de registrar a movimentação. Na saída, o lote e a validade devem corresponder ao produto efetivamente retirado.

O treinamento também apresentou um relatório de acompanhamento de produtos próximos do vencimento, com referência aos próximos 90 dias.

## 10. Fornecedor e informações financeiras

Na entrada, o fornecedor deve ser associado ao registro para permitir identificar a origem do produto. O treinamento explicou que essa informação é útil caso seja necessário verificar a procedência de um item com defeito ou vencido.

Também foram demonstrados campos de custo unitário e custo total na entrada. No exemplo, o custo total correspondia à quantidade recebida multiplicada pelo custo unitário.

Durante o treinamento, foi orientado que os dados financeiros não precisariam ser preenchidos na saída no processo apresentado. A equipe responsável deve seguir a configuração vigente e as orientações internas da clínica.

## 11. Relatórios e painéis de estoque

O saldo consolidado não era consultado diretamente no formulário de movimentação. A orientação apresentada foi acessar **Relatórios > Painéis** e selecionar o painel de estoque.

Foram demonstradas visualizações que permitiam acompanhar:

- saldo acumulado por produto;
- entradas e saídas por período;
- consumo de estoque por produto;
- detalhes das movimentações;
- lote e data de validade;
- controle de validade dos próximos 90 dias;
- informações de custo em visualizações específicas.

No exemplo prático, após registrar uma entrada de 20 unidades e uma saída de 10, o painel foi atualizado e apresentou saldo acumulado de 10 unidades para o produto utilizado no exercício.

Esse exemplo comprova a demonstração do cálculo no painel durante a reunião, mas não representa uma conferência do inventário físico da clínica.

## 12. Treinamento e participação da equipe

Na gravação de 29/09/2026, foi apresentado o acesso ao menu CRM > Stocks e a lógica das movimentações de entrada, saída e consulta do saldo.

Após a demonstração, a participante realizou um exercício prático:
1. selecionou um produto;
2. preencheu os dados de entrada;
3. informou quantidade, identificação, lote, validade e demais campos;
4. acessou a área de saída;
5. registrou a retirada;
6. consultou o painel de estoque para observar o saldo calculado.

A participante acompanhou o processo e realizou os lançamentos de teste com orientação durante a reunião. A gravação comprova a atividade de treinamento e a demonstração do procedimento, mas não comprova por si só a adoção contínua do processo pela equipe após o encontro.

## 13. Regras operacionais apresentadas

Com base nas orientações do treinamento, as principais regras para o registro são:

1. Registrar uma entrada quando o produto for recebido.
2. Registrar uma saída quando o produto for retirado ou consumido.
3. Utilizar o produto e o SKU corretos.
4. Informar a quantidade efetivamente movimentada.
5. Registrar a data correspondente ao fato.
6. Conferir lote e validade.
7. Associar fornecedor e documento quando aplicável.
8. Utilizar o motivo correto da movimentação.
9. Não alterar manualmente o saldo consolidado.
10. Não registrar entrada e saída no mesmo lançamento.
11. Consultar os relatórios para acompanhar o saldo e os produtos próximos do vencimento.

## 14. Situação documentada e pontos de validação

| Item | O que a evidência permite afirmar | O que ainda exige confirmação |
|---|---|---|
| Acesso ao estoque | A seção CRM > Stocks foi demonstrada no ambiente | Situação atual de acesso e permissões |
| Cadastro de produtos | Campos de identificação e dados do produto foram apresentados | Cadastro completo e atualizado de todos os itens |
| Entrada e saída | Os dois tipos de movimentação foram demonstrados e praticados em exemplo | Uso contínuo e integridade dos lançamentos reais |
| Cálculo do saldo | O cálculo automático foi demonstrado em exercício | Conciliação com inventário físico atual |
| Estoque mínimo | Campo e finalidade foram apresentados | Parâmetros aprovados para cada produto |
| Lote e validade | Campos e conferência foram orientados | Completude e atualização dos registros existentes |
| Fornecedor | Associação foi demonstrada | Cadastro e vínculo de todos os fornecedores |
| Painéis | Relatórios e controle de validade foram apresentados | Atualidade dos dados e rotina de acompanhamento |

## 15. Evidências relacionadas

A documentação deste processo está fundamentada principalmente nos seguintes registros:

- **29/09/2026:** gravação *[Treinamento] Controle de estoque 29_09*, com demonstração do acesso, cadastro, entrada, saída, rastreabilidade, cálculo de saldo, relatórios e exercício prático da participante.
- **13/08/2026:** gravação que mostra a seção Estoque no CRM e campos de identificação e quantidade de produtos.
- **11/08/2026:** treinamento que abordou procedimentos de movimentação e controle de estoque, conforme registros da reunião.

As capturas a serem adicionadas ao repositório devem mostrar apenas telas necessárias para demonstrar o processo, sem expor nomes de pacientes, informações financeiras individualizadas, credenciais ou dados confidenciais de fornecedores.

## 16. Privacidade e cuidados

O controle de estoque pode conter informações de fornecedores, documentos de compra, custos e produtos utilizados em procedimentos. Antes de publicar evidências no GitHub:
- ocultar dados pessoais de funcionários e contatos;
- ocultar dados confidenciais de fornecedores e documentos fiscais;
- evitar a exposição de custos e valores comerciais individualizados;
- não incluir dados de pacientes ou informações clínicas;
- remover credenciais, tokens e links administrativos.

## 17. Síntese

O treinamento de 29/09/2026 apresentou o controle de estoque no ambiente CRM > Stocks, estruturado a partir de registros separados de entrada e saída. O processo utiliza identificação do produto, SKU, quantidade, unidade, lote, validade, local de armazenamento, motivo da movimentação e fornecedor, além de campos de custo na entrada.

O saldo é calculado automaticamente a partir das movimentações e consultado por meio de painéis e relatórios, que também foram apresentados para acompanhar consumo e validade. A equipe recebeu orientação e realizou um exercício prático de lançamento.

Os registros comprovam a demonstração e o treinamento do processo. A conferência do inventário físico, a atualização integral dos cadastros e a adoção contínua da rotina dependem de validação operacional adicional.