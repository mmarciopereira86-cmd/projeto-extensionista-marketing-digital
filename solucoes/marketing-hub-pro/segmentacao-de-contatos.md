# Segmentação de Contatos

## 1. Objetivo

Este documento descreve a organização e a segmentação de contatos apresentada no ambiente HubSpot utilizado pela Clínica Dra. Luiza Lopes.

A documentação registra:
- a diferença entre lead, paciente e outros tipos de relacionamento;
- a separação entre tipo de contato, fase do ciclo de vida e status do lead;
- as listas e pastas de segmentação demonstradas;
- os critérios apresentados para aniversariantes, reativação e acompanhamento;
- a revisão da base importada;
- o uso de listas em campanhas de marketing;
- as limitações e validações necessárias.

A descrição é baseada nas reuniões de implementação e validação realizadas em 13/05/2026, 26/06/2026 e 20/07/2026, além dos treinamentos de agosto e setembro. Os quantitativos citados são fotografias da base em datas específicas e não representam a situação atual da conta.

## 2. Registros de referência

| Data | Registro | Conteúdo relacionado à segmentação |
|---|---|---|
| 13/05/2026 | [Implementação HUBSPOT] Dra Luiza Lopes & Hal Company | Revisão da base importada, planilha de conferência, listas por aniversário e reativação |
| 26/06/2026 | [Encerramento do Projeto] Marketing Pro | Limite de contatos de marketing, separação entre leads e pacientes e identificação de dados incompletos |
| 20/07/2026 | [Validação de estrutura] Dra Luiza Lopes & Hal Company | Padronização de tipo de contato, ciclo de vida e status comercial |
| 05/08/2026 | [Treinamento] Dra Luiza Lopes & Hal Company | Orientação sobre propriedades, classificação e preenchimento de contatos |
| 06/08/2026 | [Treinamento] Dra Luiza Lopes & Hal Company | Demonstração de propriedades e critérios de acompanhamento |
| 12/08/2026 | [Treinamento + Encerramento de Projeto] Dra Luiza & Hal Company | Revisão de filtros e classificação de contatos |
| 25/06/2026 e 23/09/2026 | Treinamentos e campanha de e-mail marketing | Uso de listas na preparação e seleção de destinatários |

## 3. Conceitos de classificação utilizados

Durante a validação de 20/07/2026, foi explicado que a organização da base precisava separar três dimensões diferentes. Elas não devem ser tratadas como um único campo.

### 3.1 Tipo de contato

O tipo de contato identifica a natureza do relacionamento com a clínica.

Na estrutura apresentada, foram discutidas as seguintes classificações:

| Tipo | Utilização explicada |
|---|---|
| Lead | Pessoa cadastrada ou interessada que ainda não realizou consulta na clínica |
| Paciente | Pessoa que já passou a ser atendida pela clínica |
| Fornecedor | Empresa ou pessoa que fornece produtos ou serviços |
| Parceiro comercial | Contato associado a uma parceria ou relacionamento comercial |
| Funcionário | Integrante da equipe da clínica |
| Outro | Outras situações administrativas que não se enquadram nas categorias anteriores |

A separação entre lead e paciente foi tratada como classificação clínica/comercial. Fornecedores, parceiros e funcionários foram apresentados como tipos administrativos, para evitar que fossem classificados incorretamente como potenciais pacientes.

### 3.2 Fase do ciclo de vida

A fase do ciclo de vida representa a situação mais ampla do relacionamento da pessoa com a clínica.

Nas reuniões de validação, foram explicadas as seguintes fases:

- **Novo contato:** registro recém-cadastrado, ainda sem consulta realizada;
- **Paciente ativo:** pessoa que já realizou consulta ou passou a ser atendida pela clínica;
- **Paciente inativo:** paciente que está há um período sem consulta ou sem retorno, conforme os critérios operacionais definidos pela clínica.

O treinamento explicou que a classificação como paciente ativo deveria refletir a conversão efetiva em atendimento, e não apenas o preenchimento de um formulário ou a entrada do contato na base.

A definição de paciente inativo depende da rotina e da recorrência dos procedimentos. As listas de reativação demonstradas utilizavam períodos diferentes, mas não foi estabelecido um único prazo universal para todos os tratamentos.

### 3.3 Status do lead

O status do lead acompanha o andamento comercial do contato até a conversão em consulta ou a perda da oportunidade.

A estrutura explicada em 20/07/2026 foi:

| Status | Quando utilizar |
|---|---|
| Novo | Contato que acabou de entrar na base e ainda não recebeu tentativa de contato |
| Tentativa de contato | A equipe iniciou uma tentativa de comunicação, mas ainda não estabeleceu uma conversa ativa |
| Em atendimento | A equipe já está conversando com a pessoa, mas ainda não há consulta agendada |
| Agendado | A pessoa confirmou ou agendou uma consulta |
| Perdido | O contato não demonstrou interesse ou não avançou para uma consulta, conforme a situação analisada |

Foi orientado que o status **Agendado** deveria ser utilizado quando a pessoa efetivamente convertesse o interesse em consulta. Não deveria ser usado apenas porque houve uma conversa ou tentativa de contato.

### 3.4 Relação entre os três campos

O treinamento apresentou uma sequência de referência:

1. Um novo interessado entra na base: tipo de contato **Lead**, ciclo de vida **Novo contato** e status do lead **Novo**.
2. A equipe começa a tentar falar com a pessoa: o tipo continua como **Lead**, o ciclo de vida continua como **Novo contato** e o status muda para **Tentativa de contato**.
3. A equipe estabelece uma conversa ativa: o tipo continua como **Lead**, o ciclo de vida continua como **Novo contato** e o status passa para **Em atendimento**.
4. A pessoa agenda ou confirma uma consulta: o tipo passa a **Paciente**, o ciclo de vida passa a **Paciente ativo** e o status comercial passa a **Agendado**.
5. Quando um paciente deixa de retornar por período compatível com a rotina da clínica, a fase do ciclo de vida pode ser atualizada para **Paciente inativo**, para apoiar o acompanhamento e a reativação.

Essa sequência foi apresentada como orientação de padronização. A atualização dos campos deveria ocorrer sempre que houvesse uma mudança real no relacionamento ou no atendimento.

## 4. Estrutura de listas e pastas demonstrada

Na reunião de implementação de 13/05/2026, foi apresentada a área **CRM > Segmentos > Listas**.

Na tela demonstrada havia 46 listas no total, separadas em listas de contatos e de negócios. A transcrição registra 38 listas de contatos e 8 listas de negócios. Esses números são o retrato da tela naquela reunião, não um inventário atualizado da conta.

As listas estavam organizadas em pastas com temas como:

- reativação de pacientes;
- aniversários;
- interesse em procedimentos;
- interesse do paciente;
- controle financeiro;
- procedimentos;
- acompanhamento de clientes.

O objetivo das pastas era facilitar a localização das listas e permitir que a equipe consultasse grupos específicos sem precisar pesquisar cada contato individualmente.

A gravação também demonstrou que a tela de gerenciamento permitia consultar nome da lista, quantidade de registros, tipo, objeto, criador ou responsável pela atualização e pasta associada.

## 5. Listas de aniversariantes

### 5.1 Organização

Na reunião de 13/05/2026, foram demonstradas listas de aniversariantes organizadas por mês, além de uma lista geral que permitia consultar aniversários por período.

A lista mensal de janeiro, por exemplo, utilizava a data de nascimento para identificar os registros com aniversário entre 1º e 31 de janeiro. Na demonstração, foram exibidos 146 registros naquela lista.

As colunas apresentadas incluíam:
- nome;
- data de nascimento;
- telefone;
- indicação se o contato era paciente;
- tipo de procedimento.

O número 146 é um exemplo da tela apresentada em maio de 2026. Não representa a quantidade atual de aniversariantes.

### 5.2 Finalidade da lista

A lista foi apresentada principalmente como ferramenta de consulta e organização. Ela permitia que a equipe identificasse quem fazia aniversário em determinado mês e, caso houvesse uma campanha planejada, selecionasse o público correspondente.

### 5.3 Não havia envio automático de aniversário configurado

Durante a reunião, a clínica perguntou se os contatos da lista receberiam automaticamente uma mensagem de aniversário.

A explicação registrada foi que a lista já estava criada, mas o envio automático de uma mensagem de aniversário ou promoção ainda exigiria a criação de um workflow e de um modelo de mensagem específico.

Também foi alertado que a lista mensal demonstrada usava a data de nascimento e não filtrava, por si só, somente pacientes. Por isso, ativar uma mensagem automática sem antes identificar quem realmente era paciente poderia enviar comunicações inadequadas a pessoas que nunca haviam sido atendidas.

**Situação documentada:** listas mensais de aniversário demonstradas; automação de mensagens promocionais ou de felicitação não comprovada como configurada naquele encontro.

## 6. Listas de reativação de pacientes

Na reunião de 13/05/2026, foram apresentadas listas de reativação com referências de períodos de:
- 60 dias;
- 90 dias;
- 120 dias.

Também foi demonstrada uma lista de pacientes sem histórico de consulta.

A intenção era permitir que a equipe identificasse pacientes que estavam há determinado período sem retorno ou que ainda não possuíam histórico de consulta registrado.

### 6.1 Critério da lista de pacientes sem histórico de consulta

A demonstração da lista apresentou condições relacionadas à ausência de informação de última consulta e de data/hora de consulta. A reunião explicou que os filtros já estavam configurados naquele momento e que a equipe poderia consultar os registros sem alterar as condições da lista.

A gravação também apresentou uma visualização com colunas de nome, telefone, situação do contato e tipo de procedimento. As colunas poderiam ser ajustadas para incluir outros dados, como e-mail.

### 6.2 Atualização dinâmica

A explicação dada na reunião foi que as listas acompanhavam as alterações feitas nos contatos. À medida que a equipe atualizava a data de consulta, o histórico ou a fase do ciclo de vida, os registros poderiam entrar ou sair das listas correspondentes.

A gravação também apresentou a área de análise do segmento, com gráficos e movimentações de entrada e saída dos contatos.

**Limite:** a demonstração comprova a apresentação dos filtros e da movimentação dinâmica das listas naquela data, mas não substitui uma conferência atual dos critérios e do histórico de execução.

## 7. Listas de interesse em procedimentos

Na reunião de 13/05/2026, foram identificadas pastas ou grupos destinados a interesses em procedimentos e interesses dos pacientes.

A finalidade apresentada era permitir que a clínica consultasse contatos conforme o interesse registrado no CRM, facilitando a organização dos atendimentos e a preparação de campanhas relacionadas a determinados serviços.

Os registros consultados não fornecem a relação completa dos nomes das listas, nem os critérios individuais de cada procedimento ou os quantitativos de cada segmento. Por isso, não são inventadas listas específicas ou filtros que não aparecem nas evidências disponíveis.

Para completar o inventário, cada lista atual deverá ser conferida diretamente no HubSpot, registrando:
- nome exato;
- procedimento ou interesse associado;
- propriedade utilizada no filtro;
- valores aceitos;
- quantidade de registros;
- pasta em que está armazenada;
- data da última atualização.

## 8. Listas de acompanhamento de clientes

A reunião de 13/05/2026 também apresentou uma pasta de acompanhamento de clientes, com listas relacionadas a pacientes ativos, inativos e sem interesse ou sem histórico.

Foi explicado que essas listas dependiam do preenchimento correto das propriedades de contato. À medida que a equipe atualizava a classificação e os dados, os registros eram refletidos nas listas correspondentes.

A gravação demonstra a utilização das listas para consulta e acompanhamento, mas não comprova que todos os registros da base estivessem classificados corretamente ou que a rotina de atualização fosse executada de forma contínua.

## 9. Segmentação para campanhas de e-mail marketing

### 9.1 Contatos de marketing e contatos não destinados a marketing

Na reunião de 26/06/2026, foi explicado que o plano apresentado possuía um limite de 2.000 contatos de marketing. Durante aquela reunião, a tela indicava aproximadamente 1.713 contatos de marketing utilizados.

A orientação foi separar:
- leads e contatos que poderiam ser utilizados em ações de marketing;
- pacientes e outros registros que deveriam permanecer como contatos não destinados a campanhas, conforme a classificação explicada no treinamento.

Foi informado que o plano permitia armazenar um número muito maior de contatos não destinados a marketing. Assim, a classificação correta era importante tanto para a organização da base quanto para a utilização do limite de contatos de marketing.

O limite e o uso de 1.713 registros são dados históricos de 26/06/2026 e não devem ser tratados como limite ou consumo atual sem consulta ao plano e à conta vigentes.

### 9.2 Lista utilizada em campanha

Na reunião de 23/09/2026, foi selecionada a lista denominada **Contatos de e-mail marketing** para a campanha “Condições especiais”. Na tela, a lista apresentava 1.610 registros.

Esse número representa o tamanho da lista selecionada naquela campanha, não o total efetivamente entregue. A transcrição não permite confirmar com segurança o total entregue, aberto ou clicado. Esses resultados devem ser obtidos no relatório da campanha.

### 9.3 Cuidados com a seleção de destinatários

Os treinamentos orientaram a conferir a lista e o tipo de assinatura antes do envio. Também foi demonstrada a escolha do tipo de assinatura relacionado a promoções e ofertas.

O simples fato de um contato estar cadastrado ou ter preenchido um formulário não deve ser interpretado automaticamente como autorização para receber qualquer tipo de comunicação promocional. A equipe deve respeitar as preferências e assinaturas registradas para cada contato.

## 10. Revisão e higienização da base importada

### 10.1 Origem e referência de conferência

Na reunião de 13/05/2026, foi apresentada uma planilha de referência para conferir os dados importados do sistema anterior, identificado na gravação como Medx.

A planilha reunia informações de contato em uma ordem padronizada, incluindo nome, e-mail, telefone, WhatsApp, data de nascimento e outros dados cadastrais disponíveis.

Foi explicado que a planilha funcionaria como referência para conferência e também como cópia de apoio dos dados da clínica. A atualização da planilha não alterava automaticamente o HubSpot: a equipe deveria consultar a linha correspondente, abrir o contato no CRM, comparar os campos e realizar a atualização necessária no próprio sistema.

### 10.2 Problemas identificados na importação

Na reunião de 26/06/2026, foram mencionados problemas da base importada, entre eles:
- 636 registros sem e-mail;
- números de telefone duplicados em contatos diferentes;
- dados cadastrais que precisavam ser conferidos;
- dificuldade para identificar com segurança quais registros já correspondiam a pacientes e quais ainda eram leads.

Esses quantitativos e observações referem-se à análise feita naquela reunião. Não comprovam que os mesmos problemas permaneçam na base atual.

### 10.3 Procedimento de conferência orientado

O procedimento explicado à equipe foi:

1. localizar o contato na planilha de referência;
2. pesquisar o registro correspondente no HubSpot;
3. conferir nome, e-mail, telefone, WhatsApp e demais dados disponíveis;
4. corrigir os campos no HubSpot quando necessário;
5. verificar o tipo de contato, a fase do ciclo de vida e o status do lead;
6. marcar na planilha que aquele registro já foi conferido;
7. seguir para o próximo contato, evitando revisar novamente os registros já validados.

Foi explicitado que a planilha servia como referência e que as alterações nela não eram sincronizadas automaticamente com o CRM.

### 10.4 Tratamento de contatos sem e-mail ou telefone

Na reunião de 26/06/2026, foi orientado que um contato sem e-mail, mas com telefone válido, poderia ser mantido para permitir o relacionamento por telefone ou WhatsApp.

Na validação de 20/07/2026, a equipe reiterou a orientação discutida com a clínica de excluir registros sem e-mail e sem telefone, pois não havia um canal de contato disponível. Essa decisão deve ser observada conforme a orientação e as regras internas da clínica, com cuidado para não excluir registros que tenham dados complementares em outros campos.

Quando a origem de um contato não pudesse ser identificada com segurança, a orientação foi deixar o campo em branco em vez de inserir uma origem presumida.

### 10.5 O que caracteriza telefone duplicado

A reunião de 26/06/2026 esclareceu que telefone duplicado se referia a números associados a contatos diferentes — por exemplo, quando duas pessoas distintas estavam cadastradas com o mesmo número — e não simplesmente à existência de dois campos de telefone no mesmo contato.

Também foi discutido que membros de uma mesma família poderiam compartilhar um número de telefone. Por isso, a duplicidade exigia conferência antes de qualquer exclusão ou alteração.

## 11. Revisão dos filtros e da classificação em julho e agosto

Na validação de 20/07/2026, foi apresentada a padronização de tipo de contato, ciclo de vida e status do lead. A reunião reforçou que os registros deveriam ser atualizados à medida que o relacionamento avançasse.

Durante o treinamento de 06/08/2026, foram demonstrados os critérios de pontuação e a consulta a propriedades dos contatos. Na ocasião, a tela apresentou 183 pacientes ativos e 1.024 novos contatos em um dos filtros exibidos.

Em 12/08/2026, foram realizadas novas consultas e revisões dos filtros de contatos. A transcrição apresenta contagens diferentes das reuniões anteriores, o que demonstra que os totais mudavam conforme os registros eram atualizados e os filtros utilizados.

Esses números não devem ser somados nem comparados como se fossem uma série estatística única. São resultados de filtros e momentos distintos, sem padronização suficiente para uma análise de evolução da base.

## 12. Análise e acompanhamento dos segmentos

Na reunião de 13/05/2026, foi demonstrada a área de análise das listas, com informações sobre:
- quantidade de registros em cada lista;
- evolução do tamanho do segmento;
- entradas e saídas de contatos;
- movimentações recentes;
- gráficos e visualizações por período;
- atividades de e-mail, formulário e visitas ao site associadas aos contatos, quando esses dados estavam disponíveis.

A tela permitia visualizar o histórico de movimentação e identificar quando uma alteração de propriedades fazia o contato entrar ou sair de determinado segmento.

A existência desses recursos não comprova, por si só, que todos os segmentos possuíam dados completos ou que seus filtros estavam validados para uso atual.

## 13. Inventário resumido dos segmentos documentados

| Pasta ou segmento identificado | Critério ou finalidade demonstrada | Situação nas evidências |
|---|---|---|
| Aniversariantes | Data de nascimento, com listas separadas por mês e uma lista geral | Listas demonstradas em 13/05/2026; envio automático de aniversário não configurado naquele encontro |
| Reativação de pacientes | Períodos de referência de 60, 90 e 120 dias | Listas e filtros apresentados como configurados em 13/05/2026 |
| Pacientes sem histórico de consulta | Ausência de informações de última consulta e data/hora, conforme filtro demonstrado | Lista apresentada em 13/05/2026 |
| Interesse em procedimentos | Organização por interesse registrado no contato | Pasta identificada; critérios individuais não detalhados nas transcrições consultadas |
| Interesse do paciente | Segmentação de contatos conforme interesse | Pasta identificada; inventário completo de filtros pendente |
| Acompanhamento de clientes | Consulta de pacientes ativos, inativos e registros a acompanhar | Pasta apresentada em 13/05/2026; dependente de atualização de propriedades |
| Contatos de e-mail marketing | Seleção de destinatários para campanhas promocionais autorizadas | Lista utilizada em 23/09/2026, com 1.610 registros exibidos |
| Controle financeiro e procedimentos | Organização de listas de apoio a registros e processos internos | Pasta identificada; critérios individuais devem ser conferidos no ambiente |

A tabela não representa o inventário completo das 46 listas exibidas em maio. Registra apenas as pastas e segmentos cuja finalidade pôde ser identificada nos registros consultados.

## 14. Situação documentada e pontos de validação

| Item | O que as reuniões comprovam | O que ainda deve ser conferido |
|---|---|---|
| Estrutura de 46 listas | Quantidade apresentada em 13/05/2026, incluindo listas de contatos e negócios | Quantidade, nomes e status atuais |
| Listas de aniversário | Listas mensais e geral demonstradas | Critérios e registros atuais; não presumir disparo automático |
| Listas de reativação | Períodos de 60, 90 e 120 dias apresentados | Regras atuais, filtros e situação de publicação |
| Listas de interesse | Pastas identificadas | Critérios individuais e quantitativos |
| Tipo de contato | Classificação de leads, pacientes e outros relacionamentos explicada | Consistência atual dos registros |
| Ciclo de vida | Novo contato, paciente ativo e paciente inativo explicados | Atualização e regras aplicadas na base atual |
| Status do lead | Novo, tentativa, em atendimento, agendado e perdido explicados | Consistência e preenchimento atual |
| Base importada | Dados sem e-mail e telefones repetidos identificados | Resultado final da higienização |
| Contatos de marketing | Limite e consumo apresentados em 26/06/2026 | Limite e consumo vigentes no plano |
| Lista para e-mail marketing | Lista usada em campanha em 23/09/2026 | Tamanho, assinatura e critérios atuais |
| Sincronização da planilha | Foi explicado que a atualização não ocorre automaticamente | Localização e versão atual da planilha de referência |

As situações de maio, junho, julho e agosto são históricas. Nenhuma pendência é considerada atual sem consulta ao ambiente vigente.

## 15. Procedimento recomendado para manter a segmentação

Com base nas orientações de treinamento, a rotina de manutenção deve considerar:

1. classificar cada novo contato conforme o tipo de relacionamento;
2. atualizar a fase do ciclo de vida quando houver conversão em paciente ou mudança de situação;
3. atualizar o status do lead após cada tentativa, conversa ou agendamento;
4. preencher somente a origem que puder ser identificada;
5. conferir dados cadastrais e evitar a criação de registros duplicados;
6. atualizar as informações do CRM após cada interação relevante;
7. revisar os filtros de aniversariantes e reativação antes de utilizá-los em campanhas;
8. confirmar as assinaturas e preferências de comunicação antes de selecionar destinatários;
9. conferir a lista e seu tamanho antes de cada envio;
10. validar periodicamente os critérios das listas dinâmicas no ambiente atual.

Esta rotina sintetiza as orientações apresentadas nos treinamentos. Não constitui prova de que todas as etapas já sejam cumpridas continuamente pela equipe.

## 16. Privacidade e cuidados com os dados

As listas de contatos podem conter dados pessoais e informações relacionadas ao atendimento da clínica. Para evidências públicas no GitHub:
- não publicar nomes, telefones, e-mails ou datas de nascimento reais;
- não anexar a planilha completa de pacientes;
- não divulgar interesses, procedimentos ou histórico clínico individualizado;
- não compartilhar exportações de listas;
- ocultar identificadores de pacientes e funcionários;
- utilizar capturas anonimizadas e resultados agregados;
- não publicar credenciais, links administrativos ou tokens.

A planilha de referência e os registros completos devem permanecer no ambiente autorizado da clínica.

## 17. Evidências relacionadas

Registros utilizados:
- **13/05/2026 — [Implementação HUBSPOT] Dra Luiza Lopes & Hal Company:** planilha de referência, pastas e listas, aniversariantes e reativação.
- **26/06/2026 — [Encerramento do Projeto] Marketing Pro:** contatos de marketing, limite de utilização, dados incompletos e duplicidades.
- **20/07/2026 — [Validação de estrutura] Dra Luiza Lopes & Hal Company:** padronização de tipo de contato, ciclo de vida e status do lead.
- **06/08/2026 — [Treinamento] Dra Luiza Lopes & Hal Company:** consulta de propriedades e filtros de contatos.
- **23/09/2026 — [Email Marketing] Ajuda com email marketing:** utilização da lista de contatos de e-mail marketing em campanha.

As gravações completas permanecem no ambiente autorizado de Teams/SharePoint. O GitHub deve conter somente capturas aprovadas e anonimizadas.

## 18. Síntese

A segmentação apresentada no projeto foi estruturada para separar leads, pacientes e outros tipos de relacionamento, acompanhar a evolução comercial dos contatos e organizar listas utilizadas na rotina de atendimento e nas ações de marketing.

As reuniões demonstraram listas de aniversariantes, reativação por períodos de 60, 90 e 120 dias, pacientes sem histórico de consulta, interesses em procedimentos, acompanhamento de clientes e contatos de e-mail marketing. Também foram apresentados filtros dinâmicos que refletiam alterações realizadas nas propriedades dos contatos.

A revisão da base importada identificou registros sem e-mail, telefones repetidos e dúvidas sobre a classificação de pacientes e leads. A equipe recebeu orientação para utilizar a planilha de referência, conferir os contatos individualmente e atualizar o CRM, lembrando que a planilha não sincronizava automaticamente com o sistema.

A documentação não presume que todas as listas ou classificações estejam atualizadas atualmente. A quantidade, os filtros, os critérios e o estado de cada segmento devem ser conferidos diretamente no HubSpot antes de serem apresentados como inventário final ou utilizados para campanhas.