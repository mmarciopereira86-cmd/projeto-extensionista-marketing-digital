# 08 — CRM e Processos Comerciais

## 1. Objetivo

Este documento consolida a utilização do CRM e a organização dos processos comerciais apresentados no projeto da Clínica Dra. Luiza Lopes, com foco no HubSpot Sales Hub Starter.

São descritas a estrutura de contatos e empresas, a classificação dos relacionamentos, a jornada de leads, o acompanhamento de consultas, a organização de negócios por pipelines, a associação entre registros e as automações demonstradas.

O conteúdo foi consolidado a partir das reuniões de implementação e validação de 13/05/2026, 16/06/2026, 16/07/2026, 20/07/2026, 28/07/2026, 05/08/2026, 06/08/2026 e 09/10/2026.

Este documento apresenta uma visão acadêmica e consolidada. Os detalhes das propriedades, etapas, campos e workflows estão nos arquivos técnicos da pasta Sales Hub Starter. A existência de uma funcionalidade demonstrada em reunião não comprova, por si só, que ela continue ativa ou que todos os registros estejam atualizados.

## 2. Solução utilizada e finalidade do CRM

O **HubSpot Sales Hub Starter** foi utilizado como base para organizar os registros de CRM e apoiar os processos de atendimento e acompanhamento comercial da clínica.

No ambiente apresentado, o CRM foi utilizado para:
- centralizar contatos e empresas;
- identificar leads, pacientes, fornecedores, parceiros e funcionários;
- registrar a origem dos contatos;
- acompanhar o ciclo de vida e o status comercial;
- armazenar informações relacionadas a consultas e procedimentos;
- associar negócios a contatos e empresas;
- organizar procedimentos, protocolos e processos financeiros em pipelines;
- consultar atividades e interações relacionadas aos contatos.

O objeto de negócios foi utilizado para finalidades mais amplas que uma oportunidade comercial tradicional. No contexto da clínica, os negócios também representavam procedimentos, protocolos e registros financeiros. Por isso, cada registro deve ser interpretado conforme seu pipeline.

## 3. Estrutura de registros: contatos, empresas e negócios

As reuniões apresentaram três objetos principais:

| Objeto | Utilização observada no projeto |
|---|---|
| Contatos | Pessoas relacionadas à clínica, incluindo leads, pacientes, funcionários, fornecedores e parceiros |
| Empresas | Organizações relacionadas à clínica, como fornecedores e empresas parceiras |
| Negócios | Registros organizados em pipelines para procedimentos, protocolos e processos financeiros |

Os contatos permitiam centralizar dados pessoais, canais de comunicação, origem, interesse, classificação comercial e histórico de relacionamento.

As empresas eram utilizadas para organizar informações empresariais e associar pessoas à respectiva organização. Os negócios eram utilizados para acompanhar processos com etapas e propriedades próprias, conforme o pipeline selecionado.

## 4. Classificação e organização dos contatos

### 4.1 Tipo de contato

Na validação de julho de 2026, foi apresentada uma propriedade personalizada para diferenciar a natureza do relacionamento:

| Tipo | Utilização apresentada |
|---|---|
| Lead | Pessoa cadastrada ou interessada que ainda não se tornou paciente |
| Paciente | Pessoa que já passou a ser atendida pela clínica |
| Fornecedor | Contato relacionado ao fornecimento de produtos ou serviços |
| Parceiro | Pessoa ou organização vinculada a uma parceria |
| Funcionário | Integrante da equipe da clínica |
| Outro | Situação que não se enquadra nas demais classificações |

A classificação tinha como finalidade evitar que todos os registros fossem tratados como potenciais pacientes e permitir a distinção entre relacionamentos comerciais, administrativos e de atendimento.

### 4.2 Origem do contato

Foi demonstrada uma propriedade para registrar como a pessoa chegou à clínica. Entre as opções apresentadas estavam:
- indicação;
- presencial;
- WhatsApp;
- TikTok;
- Instagram;
- Facebook;
- Google;
- e-mail;
- formulário;
- chatbot;
- ligação.

A origem deveria representar o canal efetivamente utilizado. Quando não fosse possível identificar a origem com segurança, a orientação era deixar o campo sem preenchimento, em vez de selecionar uma opção presumida.

Foi demonstrado também o uso do campo de indicação. Quando a pessoa que realizou a indicação já existia como contato no CRM, era possível associar o registro existente; quando não existia, a informação poderia ser registrada manualmente.

### 4.3 Fase do ciclo de vida

A fase do ciclo de vida representava a situação mais ampla do relacionamento com a clínica. As classificações apresentadas incluíam:
- **Novo contato:** pessoa recém-cadastrada, ainda sem consulta realizada;
- **Paciente ativo:** pessoa que já realizou consulta ou passou a ser atendida;
- **Paciente inativo:** paciente sem retorno por um período, conforme os critérios operacionais adotados.

As reuniões alertaram que o período de inatividade não deveria ser aplicado da mesma forma a todos os tratamentos. A duração do ciclo de retorno depende do procedimento ou protocolo realizado. Por isso, este documento não estabelece um prazo universal para classificar um paciente como inativo.

### 4.4 Status do lead

O status do lead acompanhava o avanço comercial do contato. As etapas apresentadas foram:
- **Novo:** contato recém-recebido;
- **Tentativa de contato:** a equipe iniciou a comunicação;
- **Em atendimento:** existe conversa ativa, mas ainda não há consulta agendada;
- **Agendado:** a consulta foi efetivamente agendada ou confirmada;
- **Perdido:** não houve conversão em consulta, conforme a situação analisada.

Tipo de contato, fase do ciclo de vida e status do lead são propriedades diferentes. A equipe recebeu orientação para mantê-las coerentes com o histórico real de cada pessoa.

## 5. Jornada comercial e atendimento

A jornada apresentada nas reuniões de julho e agosto seguia uma sequência de atualização do CRM:

1. receber ou cadastrar o contato;
2. conferir se já existe registro para evitar duplicidade;
3. identificar a origem, quando conhecida;
4. classificar o tipo de contato;
5. atribuir o proprietário à pessoa que assumirá o atendimento;
6. registrar a tentativa de comunicação;
7. atualizar para Em atendimento quando houver conversa ativa;
8. registrar o interesse e as informações necessárias;
9. avançar para Agendado quando existir consulta efetivamente marcada;
10. atualizar o tipo de contato e o ciclo de vida quando houver conversão em paciente;
11. manter o histórico de consultas, procedimentos e interações atualizado.

A reunião de 20/07/2026 reforçou que uma conversa ou tentativa de contato, por si só, não representa agendamento. O status Agendado deveria ser utilizado somente quando a consulta estivesse efetivamente marcada ou confirmada.

A estrutura detalhada da jornada está em [solucoes/sales-hub-starter/processos-comerciais.md](../solucoes/sales-hub-starter/processos-comerciais.md).

## 6. Proprietário do contato e responsabilidades

No treinamento de 16/06/2026, foi demonstrado que contatos criados automaticamente pelo formulário do site poderiam surgir sem proprietário definido. A orientação foi atribuir o contato à pessoa que efetivamente assumiria o atendimento.

Na criação manual, o HubSpot podia preencher inicialmente o proprietário com o usuário conectado. A equipe deveria conferir se essa pessoa era realmente responsável pelo relacionamento.

As reuniões também apresentaram uma divisão funcional entre:
- responsável pelo primeiro contato, triagem e agendamento;
- responsável pela conferência dos agendamentos e criação dos negócios de procedimentos ou protocolos;
- equipe responsável por registrar o resultado do atendimento;
- responsável pelo acompanhamento financeiro;
- responsáveis pela atualização da base e dos dados cadastrais.

A documentação descreve essas funções sem fixar nomes individuais como responsáveis permanentes, pois a distribuição atual de tarefas deve ser confirmada com a clínica.

## 7. Dados cadastrais e propriedades de atendimento

As reuniões de implementação e validação abordaram a revisão de dados cadastrais e a padronização de propriedades.

Entre as informações apresentadas estavam:
- nome;
- e-mail;
- telefone;
- WhatsApp;
- data de nascimento;
- endereço e complemento;
- origem;
- tipo de contato;
- fase do ciclo de vida;
- status do lead;
- interesse ou categoria de procedimento;
- tipo e status da consulta;
- data e horário da consulta;
- profissional responsável.

Na reunião de 28/07/2026, foi demonstrada uma distinção visual entre propriedades nativas e personalizadas no ambiente. A documentação técnica registra essa distinção como referência da tela apresentada, sem tratá-la como classificação funcional dos dados.

Também foi apresentada uma limitação na visualização de consultas com vários procedimentos no mesmo dia, realizados por profissionais diferentes e em horários distintos. Embora fosse possível selecionar mais de um procedimento e mais de um profissional, a associação individual entre cada procedimento, profissional e horário não ficava suficientemente clara. A necessidade de uma propriedade ou estrutura complementar foi discutida, mas sua conclusão posterior não está comprovada nas gravações consultadas.

## 8. Empresas e associações

Os registros de empresas foram utilizados para organizar fornecedores, organizações relacionadas e vínculos profissionais.

Na reunião de 20/07/2026, foram apresentados campos empresariais como nome, razão social, CNPJ, domínio ou site, e-mail, telefone, setor, endereço, responsável e redes sociais, quando disponíveis.

Também foi demonstrada a associação entre contatos e empresas. Um exemplo apresentado foi a associação dos integrantes da equipe ao registro da clínica, permitindo consultar as pessoas vinculadas diretamente na ficha empresarial.

O treinamento apresentou ainda o recurso de enriquecimento de dados de empresas, que podia sugerir informações como site, logotipo, endereço, setor e redes sociais. A orientação foi revisar individualmente os dados recuperados, pois poderiam estar incompletos ou desatualizados.

A documentação não afirma que todos os registros empresariais estejam completos ou que todos os dados enriquecidos tenham sido validados.

## 9. Caixa de entrada, WhatsApp e histórico de interações

Os treinamentos de junho e agosto demonstraram a utilização da caixa de entrada do HubSpot para consultar conversas e interações relacionadas aos contatos.

Foram apresentados:
- consulta de conversas;
- continuidade do atendimento;
- acesso ao histórico de mensagens;
- utilização de modelos de mensagens;
- associação entre conversa e registro do contato;
- consulta de interações originadas em canais digitais.

Em 06/08/2026, foi demonstrada a possibilidade de consultar mensagens diretas, comentários e menções do Instagram na área social conectada ao HubSpot. Quando uma pessoa demonstrasse interesse real por mensagem direta, a equipe poderia criar um contato no CRM, registrar a origem como Instagram, classificar inicialmente como Lead e atribuir um responsável quando necessário.

Os modelos de WhatsApp, aprovações da Meta e campanhas de comunicação estão detalhados em [07-marketing-digital.md](07-marketing-digital.md) e na documentação específica do Marketing Hub Pro.

## 10. Preferências de comunicação

No treinamento de 05/08/2026, foram demonstradas preferências e assinaturas de comunicação relacionadas a e-mail e WhatsApp, incluindo categorias de comunicação informativa e promocional.

A equipe recebeu orientação para consultar a situação de assinatura e o canal adequado antes de utilizar um contato em comunicações. Também foi demonstrado que o destinatário poderia gerenciar ou cancelar determinados recebimentos.

Este registro descreve a orientação operacional apresentada no CRM. Não representa auditoria jurídica nem validação integral de conformidade dos cadastros e das comunicações.

## 11. Pipelines de negócios

### 11.1 Evolução da estrutura

A estrutura de pipelines foi ampliada ao longo da implementação.

| Data | Estrutura apresentada | Observação |
|---|---|---|
| 16/07/2026 | Procedimentos, Protocolos e Financeiro | Estrutura inicial demonstrada |
| 20/07/2026 | Revisão de Procedimentos e Protocolos | Orientação para rever negócios antigos e transferir registros de protocolos |
| 09/10/2026 | Procedimentos, Protocolos, Contas a pagar e Contas a receber | Processo financeiro apresentado em dois pipelines separados |
| 09/10/2026 | Entrada e Saída de estoque | Dois pipelines adicionais para movimentações de estoque |

Na reunião de 09/10/2026, foram apresentados quatro pipelines principais relacionados à operação comercial e financeira, além de dois pipelines adicionais de estoque.

### 11.2 Procedimentos

O pipeline Procedimentos foi destinado a registrar procedimentos que não fossem classificados como protocolos recorrentes.

Na configuração apresentada em julho, foram discutidas etapas ou situações como Novo, Procedimento realizado e Não realizado. Também foi diferenciada a situação do procedimento da situação do pagamento: um procedimento poderia ter sido realizado mesmo que o pagamento ainda não tivesse sido recebido.

A orientação era registrar o resultado real do atendimento e utilizar as propriedades de pagamento separadamente.

### 11.3 Protocolos

O pipeline Protocolos foi destinado a tratamentos organizados em várias sessões ou em uma sequência recorrente de atendimentos.

A equipe recebeu orientação para diferenciar procedimentos avulsos de protocolos e revisar negócios históricos que estivessem no pipeline incorreto. A movimentação de um negócio entre pipelines exigia conferência da etapa, pois a alteração podia posicionar o registro como Novo.

As sessões realizadas, sessões restantes e situação do tratamento eram utilizadas para acompanhar a evolução do protocolo. A conclusão automática dependia das condições demonstradas no workflow.

### 11.4 Contas a pagar

O pipeline Contas a pagar foi apresentado para organizar faturas, despesas e obrigações financeiras relacionadas a fornecedores.

Na configuração financeira demonstrada em julho, foram apresentadas situações como Fatura em aberto, Vencida, Paga e Cancelado. Também foram discutidos campos relacionados a fornecedor, categoria, valor, vencimento, pagamento e observações.

Em outubro, foi apresentado um workflow para marcar faturas como vencidas quando a data de vencimento fosse ultrapassada. Os critérios técnicos completos devem ser consultados na configuração atual.

### 11.5 Contas a receber

O pipeline Contas a receber foi apresentado para acompanhar valores e parcelas que a clínica esperava receber, incluindo repasses relacionados a pagamentos parcelados.

Foi demonstrado o cadastro de parcelas como negócios associados ao paciente e ao procedimento ou protocolo de origem. Entre as informações apresentadas estavam valor da parcela, número da parcela, forma de pagamento, conta de destino, data prevista e data efetiva do recebimento.

Em 09/10/2026, foram apresentadas duas visualizações para acompanhar registros parcelados por período. A equipe informou que ainda começaria a utilizar regularmente a rotina de lançamentos.

Também foi apresentado um workflow para liquidar pagamentos de vendas. A reunião não detalha todos os filtros e ações técnicas desse fluxo, que devem ser conferidos na conta.

### 11.6 Pipelines adicionais de estoque

Na reunião de 09/10/2026, foram demonstrados dois pipelines adicionais:
- Entrada de estoque;
- Saída de estoque.

Essas estruturas eram utilizadas para registrar movimentações de produtos e concluir o lançamento correspondente. Elas devem ser documentadas separadamente dos quatro pipelines principais, pois pertencem ao processo de controle de estoque.

Os detalhes do controle de estoque estão em [10-controle-de-estoque.md](10-controle-de-estoque.md) e na documentação de estoque disponível no repositório.

## 12. Automações relacionadas ao CRM e aos processos comerciais

As reuniões demonstraram workflows associados a contatos, consultas, procedimentos, protocolos e processos financeiros.

Entre os comportamentos apresentados estavam:
- criação de contato a partir do formulário ou chatbot;
- preenchimento automático da origem correspondente e da fase Novo contato;
- envio de lembrete de consulta um dia antes, quando os dados necessários estivessem preenchidos;
- atualização para Confirmado após o clique no botão de confirmação;
- envio de mensagem após a equipe atualizar o status para Reagendado;
- envio de mensagem após a equipe registrar Faltou;
- atualização do status da consulta para Realizado após o fechamento do negócio de procedimento, conforme a regra demonstrada;
- atualização automática da data da última consulta e da data de retorno;
- envio de pesquisa de satisfação e mensagem posterior;
- mensagem de conclusão de protocolo quando o tratamento estivesse Finalizado e as sessões restantes fossem zero;
- identificação de faturas vencidas e atualização de pagamentos em workflows financeiros.

Parte importante do processo dependia da equipe: atribuir o proprietário, registrar data e horário, confirmar respostas recebidas por texto, atualizar faltas e cancelamentos, concluir procedimentos e preencher dados financeiros corretamente.

A criação automática de todos os negócios de parcelas de uma venda parcelada foi discutida em 09/10/2026, mas permaneceu sujeita a testes e limitações de licença, especialmente para parcelamentos maiores.

## 13. Criação de negócios e tarefas: limites comprovados

Nas reuniões de julho, a rotina apresentada para criar o negócio de procedimento era filtrar contatos com consulta Agendada ou Confirmada, abrir o registro e criar manualmente o negócio no pipeline Procedimentos ou Protocolos.

As gravações consultadas não comprovam que a criação de um negócio de procedimento ocorresse automaticamente a partir do simples agendamento de cada consulta.

Também não foi encontrada comprovação suficiente de um workflow que criasse uma tarefa padrão de acompanhamento para todo novo lead, com título, tipo, prazo, horário, responsável e prioridade definidos.

Esses itens devem ser conferidos diretamente nos workflows e no histórico de execução do HubSpot antes de serem descritos como funcionalidades implantadas.

## 14. Visualizações, relatórios e acompanhamento

As reuniões apresentaram listas, filtros e visualizações para localizar contatos, empresas e negócios conforme suas propriedades.

No processo financeiro, foram demonstradas visualizações de parcelas por dia ou período do mês, além de relatórios relacionados a contas a pagar, contas a receber, valores e movimentações.

Na reunião de 09/10/2026, foram apresentados relatórios financeiros e identificada a necessidade de conferir dados e associações que não apareciam como esperado em uma das visualizações. O treinamento comprova que os relatórios foram apresentados, mas não valida integralmente a consistência de todos os indicadores.

O inventário de relatórios e painéis será consolidado em [12-relatorios-e-indicadores.md](12-relatorios-e-indicadores.md).

## 15. Qualidade dos dados, permissões e governança

A implementação incluiu revisão da base importada, utilização de planilha de referência e orientação para conferir dados cadastrais, duplicidades e classificação dos contatos.

Na reunião de 26/06/2026, foram mencionados registros sem e-mail e telefones repetidos. A orientação foi comparar os dados da planilha com o CRM e realizar as atualizações diretamente no HubSpot, pois a planilha não sincronizava automaticamente as alterações.

Em 20/07/2026, foram apresentadas permissões por objeto, incluindo contatos, empresas e negócios. A reunião discutiu os riscos de exclusões e mesclagens incorretas por usuários com permissões amplas e recomendou adequar os acessos às responsabilidades de cada função.

As gravações registram a discussão e a planilha de apoio à avaliação de permissões, mas não comprovam que todas as permissões tenham sido definitivamente aprovadas e aplicadas. A configuração atual deve ser conferida na conta.

## 16. Situação documentada das funcionalidades

| Item | Evidência disponível | Situação que pode ser afirmada |
|---|---|---|
| Contatos, empresas e negócios | Reuniões de maio a outubro | Estruturas apresentadas e utilizadas nas demonstrações |
| Tipo de contato, origem e ciclo de vida | Validações de julho | Propriedades e critérios apresentados à equipe |
| Status do lead | Validações de julho e treinamentos de agosto | Jornada comercial explicada e treinada |
| Proprietário do contato | Treinamento de 16/06/2026 | Atribuição demonstrada; regra atual deve ser conferida |
| Empresas e enriquecimento de dados | Reunião de 20/07/2026 | Associação e enriquecimento apresentados, com orientação de revisão humana |
| Caixa de entrada e histórico de WhatsApp | Treinamentos de junho e agosto | Recursos apresentados e orientados à equipe |
| Preferências de comunicação | Treinamento de 05/08/2026 | Consulta e atualização demonstradas |
| Quatro pipelines principais | Treinamento de 09/10/2026 | Estruturas apresentadas |
| Pipelines adicionais de estoque | Treinamento de 09/10/2026 | Entrada e Saída demonstrados separadamente |
| Visualizações de parcelas | Treinamento de 09/10/2026 | Duas visualizações apresentadas; uso contínuo não confirmado naquele encontro |
| Automações comerciais e financeiras | Reuniões de maio, julho, agosto e outubro | Comportamentos apresentados; status atual e histórico de execução devem ser verificados |
| Criação automática de todas as parcelas | Discussão de 09/10/2026 | Testes e limitações relatados; conclusão posterior não comprovada |
| Criação automática de negócio para cada consulta | Não comprovada nas gravações consultadas | Validar workflows atuais |
| Tarefa automática para todo novo lead | Não comprovada nas gravações consultadas | Validar workflows e tarefas atuais |
| Permissões de usuários | Reunião de 20/07/2026 | Matriz discutida; aprovação final a confirmar |

As situações acima descrevem as evidências consultadas. Não significam necessariamente que as pendências históricas continuem abertas atualmente.

## 17. Privacidade e proteção das informações

O CRM contém dados pessoais e informações relacionadas ao atendimento da clínica. Por isso, o repositório público não deve reproduzir:
- nomes, telefones, e-mails ou documentos de pacientes;
- dados clínicos, histórico de atendimento ou informações sobre tratamentos vinculadas a pessoas identificáveis;
- valores financeiros, parcelas ou informações de pagamento individualizadas;
- conversas privadas ou mensagens de pacientes;
- credenciais, tokens ou links administrativos.

As capturas destinadas ao GitHub deverão utilizar registros fictícios ou de teste ou ocultar completamente as informações identificáveis. Os exemplos reais utilizados nas reuniões não devem ser copiados para a documentação pública.

## 18. Evidências relacionadas

As evidências de CRM e processos comerciais deverão ser organizadas em evidencias/03-crm-e-vendas/, com capturas autorizadas de:
- propriedades e classificações de contatos;
- origem e indicação;
- ciclo de vida e status do lead;
- visualizações do CRM;
- associação entre contatos e empresas;
- pipelines e etapas;
- visualizações de parcelamentos;
- workflows relacionados aos processos comerciais.

Registros utilizados na elaboração deste documento:
- **13/05/2026:** implementação HubSpot, listas e organização de contatos;
- **16/06/2026:** treinamento de fluxo de atendimento, formulário, criação de contato e atribuição de proprietário;
- **16/07/2026:** configuração e validação de produtos, procedimentos, protocolos e processos financeiros;
- **20/07/2026:** validação de tipo de contato, ciclo de vida, status do lead, empresas e permissões;
- **28/07/2026:** validação de propriedades e informações associadas;
- **05/08/2026 e 06/08/2026:** treinamentos de CRM, atendimento, consultas e acompanhamento;
- **09/10/2026:** treinamento de pipelines, workflows financeiros e processos relacionados.

As gravações completas permanecem no ambiente autorizado de Teams/SharePoint. O GitHub deverá conter somente capturas aprovadas e anonimizadas.

## 19. Documentação técnica relacionada

| Arquivo | Conteúdo |
|---|---|
| [solucoes/sales-hub-starter/README.md](../solucoes/sales-hub-starter/README.md) | Visão geral da utilização do Sales Hub Starter |
| [crm-e-contatos.md](../solucoes/sales-hub-starter/crm-e-contatos.md) | Contatos, empresas, propriedades, associações e governança |
| [pipelines.md](../solucoes/sales-hub-starter/pipelines.md) | Procedimentos, protocolos, contas a pagar, contas a receber e estoque |
| [processos-comerciais.md](../solucoes/sales-hub-starter/processos-comerciais.md) | Jornada de atendimento, consultas e conversão |
| [acompanhamento-de-leads.md](../solucoes/sales-hub-starter/acompanhamento-de-leads.md) | Proprietário, acompanhamento, retorno e tarefas |
| [automacoes.md](../solucoes/sales-hub-starter/automacoes.md) | Workflows de CRM, atendimento e processos financeiros |

A relação com marketing, listas e campanhas está em [07-marketing-digital.md](07-marketing-digital.md). O inventário geral de automações está em [09-automacoes-e-workflows.md](09-automacoes-e-workflows.md).

## 20. Síntese

O CRM foi utilizado para centralizar contatos, empresas e negócios e apoiar o acompanhamento comercial da Clínica Dra. Luiza Lopes. As reuniões demonstraram a padronização de tipo de contato, origem, fase do ciclo de vida e status do lead, além da atribuição de proprietário, registro de consultas, histórico de interações e associação entre pessoas, empresas e negócios.

A jornada comercial foi apresentada desde a entrada do contato até a tentativa de comunicação, atendimento, agendamento e conversão em paciente. O processo exigia atualização contínua pela equipe, especialmente para registrar dados, confirmar consultas, reagendar, registrar faltas e atualizar o resultado do procedimento.

Em outubro de 2026, foram apresentados quatro pipelines principais: Procedimentos, Protocolos, Contas a pagar e Contas a receber. Também foram apresentados dois pipelines adicionais para movimentação de estoque, Entrada e Saída. As estruturas permitiam organizar procedimentos, tratamentos por sessões e processos financeiros, mas dependiam de dados corretamente preenchidos e de validação das regras operacionais.

As reuniões demonstraram automações relacionadas a consultas, procedimentos, protocolos e processos financeiros. Entretanto, a criação automática de todas as parcelas ainda estava em avaliação, e não há comprovação suficiente de uma tarefa padrão criada automaticamente para todo novo lead ou de um negócio criado automaticamente para cada consulta.

Este documento consolida as atividades conforme as evidências disponíveis, sem presumir que demonstrações correspondam a configurações definitivas ou que todos os processos permaneçam inalterados atualmente.