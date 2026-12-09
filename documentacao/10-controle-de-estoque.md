# 10 — Controle de Estoque

## 1. Objetivo

Este documento descreve o processo de controle de estoque apresentado à Clínica Dra. Luiza Lopes no ambiente HubSpot utilizado pelo projeto.

A documentação abrange:
- identificação e cadastro dos produtos;
- registro separado de entradas e saídas;
- ajustes e transferências de estoque;
- quantidade movimentada e cálculo do saldo;
- estoque mínimo e situação do produto;
- rastreabilidade por lote e validade;
- local de armazenamento;
- associação de fornecedores e documentos;
- relatórios e painéis;
- treinamento da equipe e pontos que dependem de validação.

O conteúdo foi construído principalmente a partir das reuniões de 23/07/2026, 11/08/2026, 13/08/2026, 29/09/2026 e 09/10/2026. Os números usados nos exercícios são exemplos de treinamento, não inventário real da clínica.

## 2. Contexto e registros de referência

O controle de estoque foi discutido e desenvolvido progressivamente no ambiente utilizado pela clínica.

| Data | Registro | O que foi apresentado |
|---|---|---|
| 23/07/2026 | [Sync] Dra Luiza Lopes & Hal Company 23_07 | Discussão sobre estrutura de produtos, movimentações e identificação da pessoa responsável pelo lançamento |
| 11/08/2026 | [Treinamento + Encerramento de Projeto] Dra Luiza & Hal Company | Apresentação da estrutura de entrada e saída, status do estoque, saldo, rastreabilidade, etapas dos registros e treinamento |
| 13/08/2026 | [Treinamento + Encerramento de Projeto] Dra Luiza & Hal Company | Continuidade da configuração e prática de cadastro de movimentações e consulta de relatórios |
| 29/09/2026 | [Treinamento] Controle de estoque 29_09 | Treinamento prático de cadastro, entrada, saída, lote, validade, fornecedor, estoque mínimo e painéis |
| 09/10/2026 | [Treinamento Receitas Médicas] Dra Luiza & Hal Company | Apresentação de dois pipelines de estoque separados: Entrada e Saída, com etapas registrada e concluída |

A gravação de 29/09/2026 tem duração aproximada de 44 minutos e registra a demonstração e a prática de lançamento pela participante. Os registros de agosto mostram etapas anteriores de configuração e treinamento.

## 3. Localização e estrutura observada no HubSpot

No treinamento de 29/09/2026, o acesso ao controle de estoque foi demonstrado pelo caminho **CRM > Stocks** no ambiente utilizado pela clínica.

A tela apresentava registros em formato de tabela e visualizações de entrada e saída. A orientação foi utilizar essa área para registrar movimentações e acessar os relatórios/painéis para consultar o saldo consolidado.

Em 09/10/2026, foram apresentados dois pipelines adicionais no ambiente:
- Entrada;
- Saída.

Esses pipelines possuíam etapas para identificar se a movimentação estava registrada ou concluída. Eles são documentados aqui como estruturas de negócios de estoque apresentadas no ambiente HubSpot.

A documentação não presume que o controle de estoque seja um módulo padrão nativo do HubSpot. Ela registra a estrutura e os campos observados no ambiente configurado para a clínica.

## 4. Lógica geral do controle

O processo foi apresentado a partir de três conceitos:

1. **Entrada:** registrar o produto que chegou à clínica e passou a compor o estoque.
2. **Saída:** registrar o produto retirado ou consumido.
3. **Saldo consolidado:** consultar o resultado acumulado das entradas e saídas.

Cada registro representa uma movimentação. O saldo resulta da soma dos movimentos positivos e negativos e não deve ser digitado manualmente.

A lógica central explicada no treinamento foi:
- tudo o que chega é registrado como entrada;
- tudo o que sai é registrado como saída;
- o saldo é consultado nos relatórios;
- o registro de entrada e o registro de saída devem permanecer separados.

## 5. Cadastro e identificação dos produtos

Nas reuniões de agosto e setembro foram apresentados campos para identificar os produtos e padronizar os registros.

| Campo | Finalidade apresentada |
|---|---|
| Nome do produto/item | Identificar o insumo ou produto movimentado |
| SKU | Código de identificação do produto, geralmente conferido na embalagem ou na nota fiscal |
| Apresentação | Informar a forma do produto, como caixa, frasco, ampola, cartucho ou descartável |
| Unidade/filial | Identificar a unidade à qual a movimentação pertence |
| Estoque mínimo | Definir a quantidade de referência para acompanhamento da reposição |
| Local de armazenamento | Informar onde o produto está guardado |
| Data da movimentação | Registrar quando a entrada ou saída ocorreu |

No treinamento de 13/08/2026, foi esclarecida a diferença entre nome do produto e apresentação/descrição. Por exemplo, o nome do item podia identificar o produto, enquanto a apresentação ou descrição poderia indicar sua finalidade ou forma. A orientação foi evitar repetir o mesmo texto nos dois campos quando eles representassem informações diferentes.

Os nomes de produtos utilizados nas gravações — como luvas, algodão, enzima e toxina — foram exemplos da rotina. Não representam uma lista completa ou atualizada do estoque.

## 6. Tipos de movimentação e motivos

Durante o treinamento de 29/09/2026, foram mencionados tipos de movimentação como:
- Entrada;
- Saída;
- Ajuste;
- Transferência.

Esses tipos identificam a natureza do movimento. Foram explicados desta forma:
- Entrada: quando o produto é recebido;
- Saída: quando o produto é retirado ou consumido;
- Ajuste: quando a equipe precisa corrigir ou adequar o saldo existente durante uma conferência;
- Transferência: quando um produto é movimentado entre unidades ou filiais.

A transferência foi apresentada como uma possibilidade para o cenário de mais de uma unidade. Na reunião, a clínica estava utilizando uma unidade, portanto a necessidade de transferência entre filiais não foi demonstrada como rotina recorrente.

O tipo da movimentação também deve ser diferenciado do motivo, que explica por que a entrada ou saída ocorreu.

## 7. Registro de entrada

A entrada deve ser registrada quando o produto é recebido pela clínica. O treinamento de 29/09/2026 demonstrou o cadastro de um lote após a entrega pelo fornecedor.

Os campos apresentados incluíam:
- nome do produto;
- SKU;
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
- fornecedor associado;
- custo unitário e custo total, quando aplicáveis;
- anexo de documento ou comprovante, quando necessário.

### 7.1 Motivos de entrada

Foram discutidas opções como:
- compra ou recebimento do fornecedor;
- entrada inicial, quando o produto já havia chegado e seria cadastrado pela primeira vez;
- reposição de estoque;
- devolução;
- transferência de outra unidade;
- ajuste de inventário;
- outro motivo, conforme a configuração apresentada.

O ajuste de inventário foi explicado como opção para situações de conferência ou auditoria do estoque. A escolha deve refletir a movimentação real, sem utilizar entrada inicial para todas as compras recorrentes.

### 7.2 Fornecedor e documento de compra

Na entrada, o fornecedor deveria ser associado ao registro para permitir rastrear a origem do produto. Se o fornecedor ainda não estivesse cadastrado, foi orientado solicitar ou realizar seu cadastro antes de associá-lo.

O número do documento e os anexos podiam ser utilizados para manter referência à nota fiscal ou a outros documentos da compra. A gravação também demonstrou a possibilidade de anexar arquivos relacionados ao produto e à movimentação.

### 7.3 Exemplo de treinamento

No exercício de 29/09/2026, foi registrada a entrada de 20 unidades de luvas, com preenchimento de SKU ilustrativo, apresentação, lote, validade, local de armazenamento e fornecedor.

Os códigos, quantidades, custos e nomes utilizados durante o exercício são exemplos de treinamento e não devem ser tratados como dados reais de compra ou como saldo efetivo da clínica.

## 8. Registro de saída

A saída deve ser registrada quando o produto é retirado do estoque para consumo ou por outro motivo que reduza a quantidade disponível.

Os campos demonstrados incluíam:
- nome do produto;
- SKU;
- apresentação;
- quantidade retirada;
- tipo de movimentação como Saída;
- unidade/filial;
- data da movimentação;
- estoque mínimo;
- lote;
- validade;
- local de armazenamento;
- motivo da saída;
- documento ou referência, quando aplicável;
- observações.

O treinamento explicou que o produto, SKU, lote e validade deveriam corresponder ao item efetivamente retirado.

### 8.1 Motivos de saída

Foram mencionadas opções como:
- consumo interno;
- utilização em procedimento;
- devolução ao fornecedor;
- avaria;
- perda ou vencimento;
- outros motivos existentes na configuração.

O motivo deve permitir compreender o que aconteceu com o produto. Quando houver consumo interno, as observações podem identificar a finalidade da retirada, conforme a rotina definida pela clínica.

### 8.2 Dados financeiros na saída

No treinamento de 29/09/2026, foi orientado que os campos financeiros poderiam permanecer em branco na saída, pois o processo apresentado priorizava a quantidade retirada e o motivo. A associação do fornecedor e os dados de custo eram tratados principalmente no registro de entrada.

A configuração atual dos campos deve ser conferida antes de transformar essa orientação em regra definitiva de preenchimento.

## 9. Cálculo automático do saldo

O sistema foi apresentado como responsável por calcular o impacto de cada movimentação:
- entradas aumentam o saldo;
- saídas reduzem o saldo;
- o saldo consolidado é consultado nos relatórios/painéis.

Exemplos de treinamento:

| Movimentação | Quantidade informada | Impacto |
|---|---:|---:|
| Entrada de luvas | 20 | +20 |
| Saída de luvas | 10 | -10 |
| Saldo do exemplo | — | 10 |

Em outro exercício, foi demonstrada a entrada de 10 unidades e a saída de 2, resultando em saldo de 8. Esses exemplos comprovam o comportamento do cálculo durante os treinamentos, mas não representam uma conferência do inventário físico.

### 9.1 Regras destacadas

A equipe foi orientada a:
1. não digitar o saldo manualmente;
2. não informar quantidade negativa na saída;
3. informar a quantidade retirada como número positivo;
4. não misturar entrada e saída no mesmo registro;
5. conferir o produto e o SKU antes de salvar;
6. conferir lote e validade em cada movimentação.

O impacto positivo ou negativo deveria ser calculado pelo sistema a partir do tipo e da quantidade da movimentação.

## 10. Estoque mínimo e situação do produto

O estoque mínimo foi apresentado como uma referência definida pela clínica para cada produto. Sua finalidade é indicar quando a quantidade disponível está próxima ou abaixo do nível necessário para a rotina.

Nos treinamentos, foram utilizados exemplos de estoque mínimo de 5 ou 10 unidades. A clínica deveria definir o valor adequado por produto, considerando sua utilização e necessidade de reposição.

Em 11/08/2026, foram apresentados estados de acompanhamento do estoque:
- Disponível;
- Estoque baixo;
- Sem estoque;
- Inativo.

A explicação foi que a situação poderia ser calculada conforme o saldo e o estoque mínimo. Também foi explicado que Inativo identificava um produto que não estava mais sendo utilizado.

Na conversa, foram discutidos exemplos de limite próximo de 5 unidades para indicar estoque baixo. Os limites exatos e a regra aplicada a saldo zero ou negativo não devem ser generalizados a partir do exemplo verbal. A configuração atual precisa ser conferida por produto.

## 11. Rastreabilidade, lote e validade

A rastreabilidade foi destacada como parte importante do controle, especialmente para identificar a origem de um produto e permitir a conferência em caso de defeito, avaria ou vencimento.

Os campos demonstrados incluíram:
- número do lote;
- data de validade;
- fornecedor;
- documento relacionado à entrada;
- local de armazenamento.

A orientação foi conferir os dados na embalagem e na documentação recebida antes de registrar a movimentação. Na saída, o lote e a validade deveriam corresponder ao produto efetivamente retirado.

O treinamento também demonstrou relatórios de controle de validade para os próximos 90 dias. Esse recurso foi apresentado como visualização para localizar produtos próximos do vencimento; não se deve afirmar que havia um alerta automático por mensagem sem verificar a configuração correspondente.

## 12. Local de armazenamento

Nas reuniões de agosto e setembro, foram discutidos locais de armazenamento utilizados pela clínica, incluindo:
- estoque;
- geladeira;
- sala de procedimentos.

A clínica explicou que determinados produtos ficavam guardados na sala de procedimentos, enquanto outros poderiam ficar na geladeira ou no estoque.

A gravação de 13/08/2026 registra a discussão sobre quais locais deveriam ser disponibilizados na propriedade. A lista final de opções precisa ser conferida no ambiente atual, pois a conversa registra validação e ajustes de locais.

## 13. Fornecedores e informações financeiras

O fornecedor deveria ser associado principalmente à entrada do produto, permitindo identificar de onde veio o item caso fosse necessário tratar defeito, vencimento ou devolução.

Durante os treinamentos, foram apresentados campos de:
- custo unitário;
- custo total;
- fornecedor;
- documento;
- anexo.

O custo total foi explicado como o valor do lote recebido e o custo unitário como o valor correspondente a cada unidade. Esses dados foram utilizados em exercícios e em telas de entrada.

Houve também uma discussão de layout em agosto: a clínica solicitou que a quantidade recebida ficasse evidente no formulário de movimentação, e não fosse substituída por campos de custo. O responsável explicou que os dados de custo poderiam ficar em outra área. No treinamento de 29/09/2026, os campos financeiros foram novamente demonstrados no processo de entrada.

Por haver registros de ajustes de apresentação em datas diferentes, a disposição atual dos campos de quantidade e custo deve ser conferida na tela vigente.

## 14. Pipelines de Entrada e Saída

Nas reuniões de 11/08/2026 e 09/10/2026, foram apresentados pipelines separados para as movimentações de estoque:
- pipeline Entrada;
- pipeline Saída.

O treinamento de 11/08/2026 demonstrou duas etapas para cada processo:
- Entrada registrada e Entrada concluída;
- Saída registrada e Saída concluída.

A orientação foi manter a movimentação como registrada enquanto o lançamento estivesse sendo preenchido e movê-la para concluída depois de registrar e conferir os dados correspondentes.

Na reunião de 09/10/2026, os dois pipelines foram novamente apresentados como estruturas específicas para controlar o que entrou e o que saiu do estoque.

É importante distinguir:
- **tipo de movimentação:** Entrada, Saída, Ajuste ou Transferência;
- **pipeline:** estrutura utilizada para organizar o registro;
- **etapa do pipeline:** estado do lançamento, como registrado ou concluído;
- **saldo:** resultado calculado das movimentações, consultado nos relatórios.

O saldo consolidado não era consultado diretamente pela etapa do pipeline.

## 15. Relatórios e painéis de estoque

O saldo consolidado era consultado por meio de **Relatórios > Painéis**, no painel identificado como estoque/Stock.

Foram demonstradas visualizações de:
- saldo acumulado por produto;
- saldo acumulado por apresentação;
- quantidade de entradas e saídas por período;
- consumo mensal por produto;
- detalhes das movimentações em formato de tabela;
- data da movimentação;
- número do lote;
- data de validade;
- controle de validade dos próximos 90 dias;
- informações de estoque mínimo;
- custos em visualizações específicas.

Em 29/09/2026, após lançar entrada de 20 unidades e saída de 10 no exemplo de luvas, o painel foi atualizado e mostrou saldo acumulado de 10 unidades. Em agosto, também foram apresentados exemplos de saldo calculado e relatórios de entradas e saídas.

Essas demonstrações comprovam a apresentação dos painéis e do cálculo nos exemplos utilizados. Não comprovam, por si só, a conciliação integral dos registros com o estoque físico ou a atualização posterior de todos os produtos.

## 16. Responsabilidade pelas movimentações e acesso da equipe

Na reunião de 23/07/2026, a clínica solicitou que fosse possível identificar o nome da pessoa responsável por cada movimentação, de modo que o histórico mostrasse quem realizou o lançamento.

Na reunião de 11/08/2026, a clínica também solicitou treinamento específico para a pessoa responsável pela rotina de estoque. Foi discutido que essa pessoa utilizaria o acesso disponibilizado pela clínica, pois ainda não havia um usuário próprio para ela naquele momento.

As gravações consultadas demonstram a solicitação de identificação do responsável e a necessidade de capacitação da pessoa que executaria a rotina. Não comprovam que um campo específico de responsável pela movimentação tenha sido implantado nem que tenha sido criado um usuário individual com permissões próprias.

A atribuição individual de cada movimento e a configuração de acesso devem ser conferidas no ambiente atual. O histórico de auditoria deve ser preservado sem compartilhar credenciais entre pessoas.

## 17. Treinamento e participação da equipe

As gravações de 11/08/2026, 13/08/2026 e 29/09/2026 documentam apresentações e exercícios relativos ao controle de estoque.

No treinamento de 29/09/2026, a participante realizou um exercício prático que incluiu:
1. acessar CRM > Stocks;
2. selecionar a área de entrada;
3. cadastrar ou selecionar um produto;
4. preencher SKU, apresentação, quantidade, data, estoque mínimo, lote, validade e local;
5. selecionar o motivo da entrada;
6. associar o fornecedor;
7. registrar uma saída;
8. consultar o painel para verificar o saldo calculado.

A reunião também registrou esclarecimentos sobre nome de produto, apresentação, motivo de entrada e saída, documentação e local de armazenamento.

As gravações comprovam a orientação e a prática acompanhada. Não comprovam, por si só, que toda a equipe tenha recebido o mesmo treinamento ou que os procedimentos tenham sido adotados continuamente depois das reuniões.

## 18. Regras operacionais consolidadas

Com base nas orientações demonstradas, o processo deveria observar:

1. registrar a entrada quando o produto for recebido;
2. registrar a saída quando o produto for retirado ou consumido;
3. utilizar o nome e o SKU corretos;
4. informar a apresentação do item;
5. registrar a quantidade efetivamente movimentada;
6. selecionar a unidade/filial e a data correspondente;
7. definir o estoque mínimo conforme a necessidade do produto;
8. conferir lote e validade;
9. selecionar o local de armazenamento correto;
10. escolher o motivo real da movimentação;
11. associar fornecedor e documento na entrada, quando aplicável;
12. utilizar ajuste ou transferência somente quando a movimentação corresponder a esses casos;
13. concluir a etapa do pipeline depois de registrar e conferir a movimentação;
14. consultar o saldo no painel de estoque;
15. não alterar manualmente o saldo consolidado.

## 19. Situação documentada e pontos de validação

| Item | Evidência disponível | Validação necessária |
|---|---|---|
| Acesso CRM > Stocks | Demonstrado em agosto e setembro | Confirmar acesso, permissões e nomenclatura atuais |
| Cadastro de produtos | Campos de nome, SKU, apresentação e quantidade apresentados | Conferir catálogo completo e padronização dos itens |
| Tipos de movimentação | Entrada, Saída, Ajuste e Transferência apresentados | Confirmar opções vigentes e regras de uso |
| Pipelines de estoque | Entrada e Saída apresentados em agosto e outubro | Conferir etapas e situação atual dos pipelines |
| Entrada e saída concluídas | Etapas registrada/concluída demonstradas | Conferir se as etapas atuais mantêm esses nomes |
| Cálculo do saldo | Demonstrações de entrada e saída com cálculo automático | Conciliar com inventário físico atual |
| Estoque mínimo | Campo e finalidade demonstrados | Validar o valor por produto |
| Status do produto | Disponível, Estoque baixo, Sem estoque e Inativo apresentados | Confirmar limites e critérios atuais |
| Lote e validade | Campos e conferência orientados | Conferir completude dos registros existentes |
| Controle de validade de 90 dias | Relatório demonstrado | Confirmar filtros, período e atualização atuais |
| Local de armazenamento | Estoque, geladeira e sala de procedimentos discutidos | Conferir opções cadastradas e localização real |
| Fornecedor e documentos | Associação e anexos demonstrados | Conferir cadastros e vínculo de cada entrada |
| Custos | Campos de custo apresentados e discutidos em ajustes de layout | Confirmar localização e obrigatoriedade atuais |
| Responsável pela movimentação | Solicitação apresentada em 23/07/2026 | Confirmar se existe campo e identificação individual |
| Usuário da pessoa responsável pelo estoque | Necessidade de treinamento e acesso discutida em 11/08/2026 | Confirmar usuário próprio e permissões |
| Treinamento prático | Exercício acompanhado em 29/09/2026 | Confirmar capacitação dos demais responsáveis |
| Inventário físico | Não foi realizada auditoria física nas gravações consultadas | Fazer conciliação entre registros e quantidades reais |

As situações indicadas descrevem as evidências consultadas. Não significam necessariamente que todos os pontos de validação permaneçam pendentes atualmente.

## 20. Privacidade e cuidados com as evidências

O controle de estoque pode conter informações de fornecedores, documentos fiscais, custos e materiais utilizados em procedimentos.

Antes de publicar capturas no GitHub:
- ocultar dados pessoais de funcionários e contatos;
- ocultar informações confidenciais de fornecedores e documentos fiscais;
- não expor valores comerciais individualizados sem autorização;
- não incluir dados de pacientes ou informações clínicas;
- remover credenciais, tokens e links administrativos;
- utilizar exemplos de teste ou capturas anonimizadas.

## 21. Evidências relacionadas

Registros utilizados na elaboração deste documento:
- **23/07/2026 — [Sync] Dra Luiza Lopes & Hal Company 23_07:** solicitação de identificação da pessoa responsável pela movimentação e discussão da estrutura de estoque.
- **11/08/2026 — [Treinamento + Encerramento de Projeto] Dra Luiza & Hal Company:** demonstração dos pipelines, etapas registrada/concluída, status do estoque, saldo e necessidade de treinamento da pessoa responsável.
- **13/08/2026 — [Treinamento + Encerramento de Projeto] Dra Luiza & Hal Company:** ajustes em campos, identificação de produto, SKU, apresentação, fornecedor e relatórios.
- **29/09/2026 — [Treinamento] Controle de estoque 29_09:** treinamento prático de entrada, saída, rastreabilidade, saldo e painéis.
- **09/10/2026 — [Treinamento Receitas Médicas] Dra Luiza & Hal Company:** apresentação dos dois pipelines adicionais de estoque.

As gravações completas permanecem no ambiente autorizado de Teams/SharePoint. O GitHub deve conter somente capturas aprovadas e anonimizadas.

## 22. Síntese

O controle de estoque foi apresentado no ambiente HubSpot utilizado pela clínica por meio da área CRM > Stocks e de estruturas separadas para registrar entradas e saídas. Os registros incluíam identificação do produto, SKU, apresentação, quantidade, unidade, data, estoque mínimo, lote, validade, local de armazenamento, motivo, fornecedor e, quando aplicável, documento e informações de custo.

As reuniões de agosto e setembro demonstraram o cálculo automático do impacto de cada movimentação e a consulta do saldo consolidado nos painéis. Também foram apresentados estados como Disponível, Estoque baixo, Sem estoque e Inativo, bem como relatórios de consumo e controle de validade dos próximos 90 dias.

Em 11/08 e 09/10/2026, foram apresentados pipelines de Entrada e Saída com etapas de registro e conclusão. O treinamento de 29/09/2026 incluiu exercício prático com lançamento de entrada e saída e consulta do saldo. A clínica solicitou ainda a identificação da pessoa responsável por cada movimentação e treinamento para a responsável pelo estoque, mas as gravações consultadas não comprovam a implantação de um campo individual de responsável nem a criação de um usuário próprio.

A documentação comprova a apresentação, configuração demonstrada e treinamento do processo. A conciliação com o inventário físico, a situação atual dos campos, os limites de estoque mínimo e a adoção contínua da rotina dependem de validação adicional.