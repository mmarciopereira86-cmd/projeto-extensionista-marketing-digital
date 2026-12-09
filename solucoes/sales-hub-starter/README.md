# HubSpot Sales Hub Starter

## 1. Finalidade no projeto

O HubSpot Sales Hub Starter foi utilizado como base para organizar os registros de CRM e apoiar os processos de atendimento e acompanhamento comercial da Clínica Dra. Luiza Lopes.

No projeto, o CRM foi estruturado para centralizar informações de contatos e empresas, classificar o relacionamento com a clínica, registrar consultas e acompanhar procedimentos, protocolos e processos financeiros por meio de pipelines.

A solução também apoiou a organização da rotina da equipe, permitindo consultar os registros, atualizar propriedades, acompanhar etapas e manter o histórico das interações.

Este documento apresenta a visão geral da solução Sales Hub Starter. Os detalhes de cada estrutura, os campos e as rotinas estão distribuídos nos arquivos desta pasta.

## 2. Escopo funcional documentado

As atividades relacionadas ao Sales Hub Starter envolveram:

- organização de contatos e empresas;
- padronização das propriedades de classificação;
- identificação de leads, pacientes, fornecedores, parceiros e funcionários;
- utilização de status do lead e fase do ciclo de vida;
- organização de processos em pipelines;
- acompanhamento de consultas, procedimentos e protocolos;
- controle de contas a pagar e contas a receber;
- visualizações para consulta de registros e parcelas;
- orientação sobre responsáveis e permissões de usuários;
- associação entre contatos, empresas e negócios;
- consulta de relatórios operacionais ligados ao CRM.

O HubSpot foi utilizado como ambiente central de registro. Parte dos processos depende do preenchimento manual e correto dos dados pela equipe, mesmo quando etapas posteriores são atualizadas por automações.

## 3. Estrutura de CRM

### 3.1 Contatos

Os contatos representam as pessoas registradas no ambiente, incluindo interessados, pacientes e integrantes do relacionamento administrativo da clínica.

Na validação de 20/07/2026, foi apresentada uma propriedade de tipo de contato para distinguir:
- Lead;
- Paciente;
- Fornecedor;
- Parceiro;
- Funcionário;
- Outro.

A separação foi criada porque as propriedades de ciclo de vida e status do lead, isoladamente, não permitiam identificar todos os tipos de relacionamento existentes na base.

### 3.2 Empresas

Os registros de empresas foram utilizados principalmente para organizar fornecedores, empresas relacionadas e vínculos profissionais.

Na reunião de 20/07/2026, foi demonstrado o uso do domínio do site para preencher informações empresariais e a ferramenta de enriquecimento de dados, capaz de sugerir informações como nome, site, logotipo, endereço, setor e perfis sociais.

O treinamento orientou revisar individualmente os dados enriquecidos, pois as informações recuperadas automaticamente poderiam estar incompletas ou incorretas. A operação de enriquecimento foi apresentada como apoio à conferência, não como substituta da validação humana.

### 3.3 Negócios

O objeto de negócios foi utilizado para registrar e acompanhar processos estruturados em pipelines. No contexto da clínica, esses registros não se limitavam a oportunidades comerciais tradicionais: também foram utilizados para organizar procedimentos, protocolos e processos financeiros.

Por isso, os negócios devem ser lidos conforme o pipeline e o tipo de processo correspondente, e não todos como vendas comerciais no sentido estrito.

## 4. Classificação e jornada do contato

A validação de 20/07/2026 apresentou três dimensões distintas que deveriam ser atualizadas separadamente.

### 4.1 Tipo de contato

Identifica a natureza do relacionamento: lead, paciente, fornecedor, parceiro, funcionário ou outro.

### 4.2 Fase do ciclo de vida

A estrutura apresentada contemplava:
- **Novo contato:** registro recém-cadastrado, ainda sem consulta realizada;
- **Paciente ativo:** pessoa que já realizou consulta ou passou a ser atendida pela clínica;
- **Paciente inativo:** paciente sem retorno por um período, conforme os critérios operacionais adotados pela clínica.

### 4.3 Status do lead

A jornada comercial apresentada contemplava:
- **Novo:** contato recém-recebido;
- **Tentativa de contato:** equipe iniciou uma tentativa de comunicação;
- **Em atendimento:** existe conversa ativa, mas ainda não ocorreu agendamento;
- **Agendado:** consulta agendada ou confirmada;
- **Perdido:** contato que não avançou para consulta, conforme a situação analisada.

O treinamento reforçou que o status Agendado só deveria ser utilizado quando houvesse consulta efetivamente agendada ou confirmada. Uma conversa ou tentativa de contato, por si só, não representa conversão.

## 5. Pipelines apresentados

Na reunião de 09/10/2026, foram apresentados quatro pipelines relacionados à rotina de vendas e gestão da clínica:

| Pipeline | Finalidade apresentada |
|---|---|
| Procedimentos | Registrar procedimentos que não são protocolos recorrentes |
| Protocolos | Registrar tratamentos ou serviços organizados em protocolos com recorrência ou sessões |
| Contas a pagar | Organizar obrigações e pagamentos a fornecedores |
| Contas a receber | Organizar parcelas e valores que a clínica tem a receber, incluindo vendas parceladas |

A reunião também apresentou duas visualizações para acompanhamento de registros parcelados e parcelas do período.

### 5.1 Pipelines adicionais de estoque

Na reunião de 09/10/2026, foram apresentados separadamente dois pipelines para movimentação de estoque:
- entrada de estoque;
- saída de estoque.

Esses fluxos foram utilizados para registrar movimentações e concluir a baixa correspondente. São processos operacionais específicos e não devem ser confundidos com os quatro pipelines descritos acima.

## 6. Automações associadas aos registros

Algumas atualizações eram realizadas automaticamente após o registro de eventos ou a conclusão de etapas.

Na reunião de 09/10/2026, foi demonstrado que:
- ao concluir o negócio de procedimento, o status da consulta poderia ser atualizado para Realizado;
- existia um fluxo para marcar faturas vencidas;
- existia um fluxo para liquidar pagamentos de vendas em Contas a Receber.

A criação automática de todas as parcelas de uma venda parcelada ainda estava em avaliação. Durante a reunião, foi explicado que havia limitações de licença e que seriam necessários testes adicionais, especialmente para parcelamentos com mais parcelas.

Assim, não se deve registrar a criação automática integral de parcelas como funcionalidade concluída sem confirmação posterior.

Os detalhes dos fluxos devem ser consultados em automacoes.md, nesta pasta, e no inventário geral de documentacao/09-automacoes-e-workflows.md.

## 7. Acompanhamento de leads e rotina da equipe

O processo comercial foi apresentado como uma sequência de atualização do CRM:

1. receber ou cadastrar um novo contato;
2. classificar o tipo de contato;
3. manter o novo interessado como Lead e Novo contato;
4. registrar a tentativa de contato;
5. atualizar para Em atendimento quando houver conversa ativa;
6. alterar o status para Agendado quando a consulta estiver confirmada;
7. atualizar o tipo de contato e o ciclo de vida quando houver conversão em paciente;
8. manter o histórico e as informações do cadastro atualizados.

A equipe recebeu orientação para atualizar o CRM após cada interação relevante e evitar registros duplicados.

A atribuição de responsável, as tarefas e as rotinas de acompanhamento devem ser documentadas com base nos fluxos efetivamente demonstrados, sem incorporar automações antigas ou presumir que todos os contatos recebam o mesmo acompanhamento.

## 8. Empresas, associações e enriquecimento de dados

A reunião de 20/07/2026 demonstrou a distinção entre pesquisar um registro de contato e pesquisar uma empresa.

Também foi apresentada a associação de pessoas à empresa correspondente, como funcionários vinculados à clínica e fornecedores relacionados a seus registros.

O enriquecimento de dados foi demonstrado em um registro empresarial de exemplo. A ferramenta atualizou diversas propriedades automaticamente, mas o responsável pelo projeto orientou conferir uma a uma as informações sugeridas antes de utilizá-las.

A reunião também registrou que nem todos os contatos com domínio empresarial deveriam gerar automaticamente uma empresa. Na configuração apresentada durante a reunião de 20/07/2026, a criação automática de empresas a partir do domínio do e-mail foi desativada para evitar registros desnecessários. Essa informação descreve a configuração discutida naquela data; o estado atual da opção deve ser conferido no ambiente.

## 9. Usuários e permissões

Na reunião de 20/07/2026, foram apresentadas permissões por objeto e ferramenta, incluindo contatos, empresas e negócios.

Foi discutido que usuários com perfil de superadministrador poderiam criar, editar e excluir informações em diferentes áreas, o que representava risco de exclusões indevidas ou mesclagens incorretas.

A orientação apresentada foi definir permissões conforme a função:
- permitir à equipe de atendimento visualizar, criar e editar os contatos necessários;
- avaliar com cuidado a permissão de excluir contatos;
- restringir a manutenção de empresas a quem realmente precisasse administrá-las;
- considerar o acesso necessário aos negócios e aos pipelines conforme as responsabilidades.

A reunião registra uma planilha de apoio à validação das permissões, mas não comprova que todas as decisões de acesso tenham sido finalizadas naquela sessão. As permissões atuais devem ser consultadas na conta.

## 10. Limites e distinções importantes

- O CRM centraliza os registros, mas depende de dados atualizados pela equipe.
- Tipo de contato, ciclo de vida e status do lead são propriedades distintas.
- Um negócio pode representar um procedimento, protocolo ou registro financeiro, conforme o pipeline.
- Os pipelines de estoque são adicionais e devem ser documentados separadamente.
- A atualização automática de uma propriedade não significa que todas as etapas do processo sejam automáticas.
- A criação automática de parcelas foi discutida, mas permaneceu sujeita a teste e limitações de licença em 09/10/2026.
- O enriquecimento de dados de empresas exige revisão humana.
- Permissões de usuários devem ser conferidas antes de afirmar que estão concluídas.

## 11. Documentos desta solução

| Arquivo | Conteúdo |
|---|---|
| crm-e-contatos.md | Registros de contatos, empresas, propriedades, associações e organização do CRM |
| pipelines.md | Pipelines, objetivos, etapas e limitações de cada processo |
| processos-comerciais.md | Fluxo de atendimento, classificação e conversão de leads |
| acompanhamento-de-leads.md | Rotina de acompanhamento, tarefas, responsáveis e atualização de status |
| automacoes.md | Automações associadas ao CRM e aos processos comerciais, quando confirmadas |
| validacoes-pendentes.md | Checklist técnico para validar formulários, propriedades, pipelines, workflows, permissões e dados atuais |

A documentação geral do CRM e dos processos comerciais também está em documentacao/08-crm-e-processos-comerciais.md. O inventário consolidado de automações está em documentacao/09-automacoes-e-workflows.md. As verificações que ainda dependem de acesso à conta estão reunidas em [validacoes-pendentes.md](validacoes-pendentes.md).

## 12. Evidências de referência

Registros utilizados para esta visão geral:
- **20/07/2026 — [Validação de estrutura] Dra Luiza Lopes & Hal Company:** classificação de contatos, ciclo de vida, status do lead, empresas, enriquecimento de dados e discussão de permissões.
- **23/07/2026 — [Sync] Dra Luiza Lopes & Hal Company:** acompanhamento de consultas e procedimentos, relatórios e ajustes de filtros.
- **05/08/2026 e 06/08/2026 — Treinamentos HubSpot:** orientação de utilização de registros, propriedades e acompanhamento.
- **09/10/2026 — [Treinamento Receitas Médicas] Dra Luiza & Hal Company:** apresentação dos quatro pipelines, visualizações de parcelas, rótulos automáticos e fluxos associados.

As gravações completas permanecem no ambiente autorizado de Teams/SharePoint. O GitHub deve conter apenas capturas aprovadas e anonimizadas, sem dados pessoais, clínicos ou financeiros de pacientes.

## 13. Síntese

O Sales Hub Starter foi utilizado como base para estruturar o CRM e organizar processos comerciais e operacionais da clínica. A estrutura apresentada incluiu registros de contatos e empresas, classificação dos relacionamentos, acompanhamento da jornada de leads e pipelines para procedimentos, protocolos, contas a pagar e contas a receber.

A validação de julho de 2026 padronizou o uso de tipo de contato, fase do ciclo de vida e status do lead, destacando a necessidade de manter essas propriedades coerentes com a situação real de cada pessoa. As reuniões também demonstraram a organização de empresas, associações e enriquecimento de dados, com revisão humana das informações.

Em outubro de 2026, foram apresentados quatro pipelines principais e dois pipelines adicionais para estoque. Algumas automações atualizavam propriedades ou registros após eventos específicos, enquanto a criação automática de todas as parcelas permanecia em avaliação devido a limitações da licença e à necessidade de testes.

Este README apresenta a visão geral do Sales Hub Starter. Os detalhes operacionais e as evidências de cada recurso devem ser consultados nos documentos específicos desta pasta e confirmados no ambiente atual antes de serem descritos como plenamente ativos.