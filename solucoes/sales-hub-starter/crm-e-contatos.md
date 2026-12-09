# CRM e Contatos

## 1. Objetivo

Este documento descreve a estrutura de registros de contatos e empresas observada no HubSpot utilizado pela Clínica Dra. Luiza Lopes.

O registro foi elaborado com base nas reuniões de implementação e validação de 13/05/2026, 20/07/2026 e 28/07/2026, além da apresentação dos negócios e associações realizada em 09/10/2026.

O foco está em:
- organização e revisão de registros de contatos;
- propriedades nativas e personalizadas;
- classificação dos tipos de relacionamento;
- origem do contato;
- informações de atendimento e consulta;
- registros de empresas;
- associação entre contatos, empresas e negócios;
- enriquecimento de dados;
- preferências de comunicação;
- cuidados com duplicidade, permissões e qualidade dos dados.

Este documento não reproduz dados pessoais de pacientes. Capturas destinadas ao GitHub devem ser anonimizadas.

## 2. Estrutura de registros no CRM

Nas reuniões, foram apresentados três objetos principais do CRM:

| Objeto | Utilização observada no projeto |
|---|---|
| Contatos | Registro de pessoas, como leads, pacientes, funcionários, fornecedores e parceiros |
| Empresas | Cadastro de clínicas, fornecedores e outras organizações relacionadas à operação |
| Negócios | Registros organizados em pipelines para procedimentos, protocolos e processos financeiros |

Os negócios não representam apenas oportunidades de venda tradicionais. No ambiente da clínica, eles também foram utilizados para organizar procedimentos, protocolos e contas a pagar e a receber. A finalidade de cada negócio deve ser interpretada conforme o pipeline ao qual está associado.

## 3. Propriedades nativas e personalizadas

Na revisão de estrutura de 28/07/2026, foi apresentada uma forma visual de distinguir as propriedades:
- **Verde:** propriedades nativas do HubSpot;
- **Amarelo:** propriedades personalizadas criadas para atender às necessidades da clínica.

A distinção foi demonstrada para os objetos de contatos, empresas e negócios. Ela ajudava a equipe a reconhecer quais campos pertenciam à estrutura original da plataforma e quais haviam sido adicionados durante o projeto.

A reunião registra que as propriedades de contato estavam organizadas e que as propriedades de empresa e negócio seriam validadas nas etapas correspondentes. A cor apresentada é uma referência visual da tela demonstrada, não uma classificação funcional do dado.

## 4. Dados cadastrais do contato

Na implementação de 13/05/2026, foi apresentada a revisão dos dados importados do sistema anterior, identificado na reunião como MedX.

Os dados cadastrais e campos de contato observados incluíam:
- nome;
- e-mail;
- telefone;
- WhatsApp;
- data de nascimento;
- sexo, quando disponível;
- endereço;
- número e complemento do endereço;
- informações cadastrais adicionais existentes na base;
- fotografia do contato, quando disponível.

A reunião também mencionou campos documentais, como RG e CPF, mas observou que esses dados não estavam disponíveis para todos os registros. A documentação não reproduz valores desses campos nem recomenda sua inclusão em evidências públicas.

### 4.1 Padronização de nomes

Durante a implementação, foi orientado registrar os nomes com a primeira letra de cada nome em maiúscula e as demais letras em minúscula, evitando o uso integral de letras maiúsculas.

A finalidade era manter a visualização uniforme na lista de contatos e facilitar a busca e a leitura dos registros.

### 4.2 Telefone e WhatsApp

Na conferência de dados, foi orientado preencher os campos de telefone de forma consistente:
- quando houvesse somente um número disponível, a equipe deveria conferir como ele estava armazenado e manter a informação nos campos utilizados pela clínica;
- quando existissem dois números diferentes, deveria registrar cada número no campo correspondente;
- telefone fixo e número de WhatsApp não deveriam ser confundidos.

A equipe também recebeu orientação para verificar se o número de WhatsApp estava correto antes de utilizar modelos de mensagem ou iniciar contato.

### 4.3 Endereço e complemento

A reunião de 13/05/2026 demonstrou a separação entre endereço, número e complemento. Quando o complemento estivesse junto do endereço principal, a equipe deveria transferir essa informação para o campo apropriado.

A orientação também buscava padronizar a forma de registrar o número do endereço, evitando variações desnecessárias de escrita.

## 5. Origem do contato

Na validação de 28/07/2026, foi apresentada uma propriedade de origem com opções para identificar como a pessoa chegou à clínica.

As opções discutidas foram:
- Indicação;
- Presencial;
- WhatsApp;
- TikTok;
- Instagram;
- Facebook;
- Google;
- E-mail;
- Formulário;
- Chatbot;
- Ligação.

A equipe explicou que:
- Indicação corresponde a uma pessoa encaminhada por alguém;
- Presencial corresponde a alguém que procurou a clínica pessoalmente;
- WhatsApp corresponde ao contato iniciado por mensagem;
- Instagram, Facebook e TikTok correspondem aos canais sociais;
- Google corresponde a pessoas que localizaram a clínica por pesquisa;
- E-mail corresponde ao contato iniciado por mensagem eletrônica;
- Formulário e Chatbot correspondem às entradas realizadas pelos recursos do site;
- Ligação corresponde ao contato por telefone.

Durante a validação de 20/07/2026, foi reforçado que, quando a origem não pudesse ser identificada com segurança, o campo deveria permanecer em branco. Não se deveria preencher uma origem presumida apenas para evitar um campo vazio.

## 6. Tipo de contato

A propriedade Tipo de contato foi criada para diferenciar pessoas que tinham relações distintas com a clínica. A estrutura foi apresentada e validada nas reuniões de 20/07 e 28/07/2026.

| Tipo | Utilização explicada |
|---|---|
| Lead | Pessoa cadastrada ou interessada que ainda não se tornou paciente |
| Paciente | Pessoa que já passou a ser atendida pela clínica |
| Fornecedor | Pessoa ou contato relacionado ao fornecimento de produtos ou serviços |
| Parceiro | Contato associado a parceria comercial ou profissional |
| Funcionário | Integrante da equipe da clínica |
| Outro | Situação que não se enquadra nas demais classificações |

A propriedade foi criada porque as fases do ciclo de vida e o status do lead não identificavam, isoladamente, todos os relacionamentos administrativos existentes.

A equipe foi orientada a atualizar o tipo de contato quando a relação mudasse. Por exemplo, um lead que se tornasse paciente após agendamento deveria ter o tipo de contato atualizado para Paciente. Fornecedores, parceiros e funcionários deveriam permanecer identificados conforme a relação real com a clínica.

## 7. Fase do ciclo de vida e status do lead

A fase do ciclo de vida e o status do lead foram apresentados como propriedades diferentes do tipo de contato.

### 7.1 Fase do ciclo de vida

As classificações explicadas foram:

| Fase | Significado apresentado |
|---|---|
| Novo contato | Registro recém-cadastrado que ainda não realizou consulta |
| Paciente ativo | Pessoa que já realizou consulta ou passou a ser atendida pela clínica |
| Paciente inativo | Paciente sem retorno por período definido pela rotina de acompanhamento da clínica |

Na reunião de 20/07/2026, foi mencionado o período superior a 120 dias como referência utilizada para identificar alguns pacientes inativos. Isso não significa que o mesmo prazo seja adequado para todos os procedimentos ou protocolos.

### 7.2 Status do lead

A jornada comercial demonstrada foi:

| Status | Quando utilizar |
|---|---|
| Novo | Contato recém-recebido, ainda sem tentativa de contato |
| Tentativa de contato | A equipe iniciou uma tentativa de comunicação |
| Em atendimento | Existe conversa ativa, mas ainda não há consulta agendada |
| Agendado | A consulta foi efetivamente agendada ou confirmada |
| Perdido | O contato não avançou para uma consulta, conforme a situação analisada |

O status Agendado não deveria ser utilizado apenas porque houve uma conversa ou demonstração de interesse. A equipe deveria selecionar essa opção somente quando a consulta estivesse de fato agendada ou confirmada.

### 7.3 Consistência entre as propriedades

A orientação apresentada foi manter as propriedades coerentes. Quando um lead se convertesse em paciente, o tipo de contato deveria passar para Paciente e a fase do ciclo de vida para Paciente ativo. O status comercial deveria refletir o agendamento real.

A reunião alertou que a classificação incorreta prejudicaria a confiabilidade dos relatórios, das listas e das automações.

## 8. Outras propriedades relacionadas ao atendimento

Nas revisões de 28/07/2026, foram apresentados campos para organizar informações relacionadas a consultas e procedimentos.

Entre as propriedades discutidas estavam:
- classe ou interesse de procedimento, com possibilidade de selecionar mais de uma opção;
- tipo de procedimento;
- tipo de consulta;
- status da consulta;
- data e horário da consulta;
- profissional responsável;
- informações de indicação, quando aplicáveis.

A reunião de 28/07/2026 demonstrou ajustes na classificação dos tipos de procedimentos. A finalidade era evitar que um contato interessado em mais de uma categoria ficasse classificado de forma incompleta ou contraditória.

Também foram discutidas as diferenças entre primeira consulta, avaliação, retorno e revisão. A equipe explicou que retorno poderia representar a continuidade de um protocolo com várias sessões, enquanto revisão estava relacionada à conferência de um procedimento realizado.

Os nomes e valores das opções devem ser conferidos no ambiente atual antes de publicar um catálogo definitivo de propriedades. Este documento registra a existência e a finalidade dos campos discutidos, não uma exportação completa de todas as opções de seleção.

## 9. Empresas e dados empresariais

Os registros de empresas foram utilizados principalmente para organizar fornecedores, organizações relacionadas e vínculos profissionais.

Na reunião de 20/07/2026, foi apresentada a estrutura dos campos empresariais, incluindo:

| Propriedade apresentada | Finalidade |
|---|---|
| Nome da empresa | Identificação da organização |
| Razão social | Nome jurídico informado pela empresa |
| CNPJ | Identificação cadastral da pessoa jurídica |
| Domínio ou site | Endereço eletrônico associado à empresa |
| E-mail | Canal de contato empresarial |
| Telefone e WhatsApp | Canais de comunicação |
| Setor | Área de atuação da empresa |
| Proprietário ou responsável | Pessoa responsável pela organização |
| Endereço e complemento | Localização empresarial |
| Relacionamento | Informação relacionada ao contato mais recente ou vínculo registrado |
| Status do domínio/empresa | Indicação de situação ativa ou inativa, conforme o campo apresentado |
| É cliente? | Classificação Sim/Não |
| Redes sociais | Endereços de Facebook, Instagram ou TikTok, quando disponíveis |

A equipe validou a utilidade dos dados principais, especialmente razão social, CNPJ, setor e endereço. Os links de redes sociais foram apresentados como campos para registrar os endereços correspondentes, não como informações que seriam necessariamente preenchidas de forma automática.

## 10. Associação entre contatos e empresas

A associação entre contatos e empresas foi demonstrada para permitir a identificação de pessoas vinculadas a uma organização.

Na reunião de 20/07/2026:
- os integrantes da equipe foram associados ao registro da clínica;
- a empresa passou a exibir a lista de contatos associados;
- os registros dos funcionários podiam incluir cargo ou área de atuação;
- a equipe poderia consultar as pessoas relacionadas diretamente pela ficha da empresa.

A associação também foi apresentada como forma de organizar contatos de fornecedores e parceiros, mantendo a pessoa física vinculada à empresa correspondente quando essa relação fosse conhecida.

A decisão tomada na reunião foi manter a consulta das empresas pela área de empresas, sem acrescentar um cartão adicional à ficha de contato naquele momento, para não tornar a visualização principal mais complexa.

## 11. Enriquecimento de dados de empresas

A reunião de 20/07/2026 demonstrou o recurso de enriquecimento de dados de empresas.

O procedimento apresentado foi:
1. localizar ou criar o registro da empresa;
2. informar o domínio do site, quando disponível;
3. acionar a opção de enriquecer registro;
4. consultar as propriedades que foram preenchidas;
5. revisar os dados e corrigir informações incorretas.

Na demonstração, o recurso atualizou 19 propriedades em um registro de exemplo. Foram mencionados dados como:
- código postal e endereço;
- país e estado;
- domínio e site;
- logotipo;
- Facebook e LinkedIn;
- setor;
- quantidade de funcionários;
- receita;
- descrição e localização da empresa.

O responsável pelo projeto alertou que o enriquecimento poderia retornar informações incompletas ou desatualizadas, incluindo logotipos antigos. A orientação foi revisar cada registro individualmente antes de utilizar os dados.

A gravação também registra uma discussão sobre a criação automática de empresas a partir do domínio de e-mail dos contatos. A configuração e o comportamento efetivamente ativos precisam ser conferidos no ambiente atual, pois a reunião menciona ajustes para evitar a criação de empresas desnecessárias e também demonstra a identificação de empresa pelo domínio.

## 12. Planilha de referência e revisão da base importada

Na implementação de 13/05/2026, foi apresentada uma planilha de apoio à conferência dos dados provenientes do sistema anterior, identificado como MedX.

A planilha reunia informações dos contatos em ordem padronizada, incluindo nome, e-mail, telefone, WhatsApp e data de nascimento, entre outros campos disponíveis.

A orientação foi utilizar a planilha como referência para:
- localizar o registro correspondente no HubSpot;
- comparar os dados;
- revisar informações cadastrais;
- atualizar a classificação do contato;
- marcar na planilha que o registro já havia sido conferido.

Foi explicado que a planilha funcionava como apoio e cópia de consulta, mas não sincronizava automaticamente as alterações com o HubSpot. A atualização precisava ser realizada no registro correspondente do CRM.

### 12.1 Critérios de revisão

As reuniões orientaram:
- corrigir dados de contato incompletos quando houvesse informação confiável;
- manter registros que tivessem pelo menos um canal válido de contato, conforme a orientação discutida;
- encaminhar para exclusão os registros sem e-mail e sem telefone, conforme a decisão informada pela clínica;
- conferir duplicidades antes de excluir ou mesclar registros;
- não presumir a origem do contato;
- atualizar tipo de contato, ciclo de vida e status do lead conforme a situação real.

A reunião de 20/07/2026 também demonstrou a possibilidade de atualização em massa de propriedades para um conjunto de contatos já revisados. A operação foi utilizada para padronizar registros cuja classificação havia sido verificada.

## 13. Preferências e assinaturas de comunicação no registro do contato

Na implementação de 13/05/2026, foi demonstrado que o registro do contato incluía opções para consultar e atualizar preferências ou assinaturas de comunicação, como e-mail e WhatsApp.

A equipe recebeu orientação para:
- conferir se o número de WhatsApp estava correto;
- verificar se o canal de comunicação estava assinado antes de utilizar modelos de mensagem;
- consultar o tipo de assinatura aplicável;
- registrar a base jurídica e a justificativa conforme a configuração apresentada;
- respeitar o cancelamento ou a retirada de preferência de comunicação.

A gravação demonstra o funcionamento da área de assinaturas e a conferência desses campos antes de mensagens de atendimento. Este documento registra a orientação apresentada no treinamento; não substitui a análise jurídica ou a política de privacidade da clínica.

## 14. Rótulos e associação dos negócios ao contato

Na reunião de 09/10/2026, foi demonstrado que, ao abrir um contato, a equipe conseguia visualizar negócios associados e identificar sua natureza.

O rótulo apresentava a categoria correspondente, como:
- procedimento;
- protocolo;
- contas a receber.

O objetivo era facilitar a identificação do tipo de registro associado ao paciente, sem exigir que a equipe abrisse cada negócio individualmente para reconhecer sua finalidade.

A gravação apresentou esse rótulo como automático na visualização do contato. A relação com os detalhes de cada pipeline permanece documentada em pipelines.md.

## 15. Visualizações e organização da rotina

As reuniões demonstraram o uso de listas, filtros e visualizações para localizar contatos e empresas conforme suas propriedades.

Entre as finalidades apresentadas estavam:
- localizar novos contatos;
- consultar pacientes ativos e inativos;
- identificar fornecedores e parceiros;
- consultar registros associados a uma empresa;
- revisar contatos ainda não classificados;
- identificar registros que precisavam de atualização.

A equipe recebeu orientação para atualizar as propriedades imediatamente após cada atendimento, mensagem ou interação relevante e evitar a criação de cadastros duplicados.

A lista completa de visualizações e seus filtros deve ser conferida na conta atual. As gravações consultadas não fornecem um inventário completo e atualizado de todas as visualizações disponíveis.

## 16. Usuários, permissões e cuidados de governança

Na reunião de 20/07/2026, foram apresentadas permissões por objeto, incluindo contatos, empresas e negócios.

Foi explicado que usuários com perfil de superadministrador poderiam visualizar, criar, editar e excluir registros, o que exigia cuidado para evitar exclusões ou mesclagens indevidas.

A orientação discutida foi:
- permitir à equipe visualizar, criar e editar os contatos necessários à rotina;
- avaliar cuidadosamente a permissão de excluir contatos;
- restringir a edição de empresas a quem realmente precisasse administrar fornecedores e organizações;
- atribuir permissões de negócios conforme as responsabilidades de cada pessoa;
- utilizar o escopo de acesso adequado a cada função.

A reunião registrou uma planilha de apoio para a clínica avaliar os acessos de cada integrante. Não há confirmação de que todas as permissões tenham sido definitivamente aprovadas e aplicadas naquela sessão. A configuração atual precisa ser consultada diretamente no HubSpot.

## 17. Situação documentada e pontos a conferir

| Item | Evidência encontrada | Validação necessária |
|---|---|---|
| Propriedades nativas e personalizadas | Diferenciação visual apresentada em 28/07/2026 | Conferir a estrutura atual e os campos ativos |
| Dados cadastrais | Campos de contato revisados em 13/05/2026 | Conferir completude e atualização dos registros |
| Origem do contato | Opções apresentadas e validadas em 28/07/2026 | Conferir valores atuais e preenchimento correto |
| Tipo de contato | Lead, paciente, fornecedor, parceiro, funcionário e outro | Conferir consistência atual |
| Ciclo de vida e status do lead | Estrutura explicada em 20/07/2026 | Conferir registros e critérios atuais |
| Informações de consulta | Campos e categorias revisados em 28/07/2026 | Conferir opções atuais e uso pela equipe |
| Empresas | Campos empresariais demonstrados em 20/07/2026 | Conferir cadastros e propriedades preenchidas |
| Associação contato-empresa | Associação de funcionários e organizações demonstrada | Conferir vínculos atuais |
| Enriquecimento de dados | Demonstração de atualização de propriedades | Revisar a origem e a precisão dos dados |
| Planilha de referência | Utilizada para conferência da base importada | Confirmar versão atual e status da revisão |
| Assinaturas de comunicação | Consulta de e-mail e WhatsApp demonstrada | Conferir preferências de cada contato antes do envio |
| Permissões | Matriz de permissões discutida | Confirmar aprovações e configuração atual |
| Rótulos de negócios | Visualização de procedimento, protocolo e contas a receber em 09/10/2026 | Conferir comportamento atual nos registros |

## 18. Cuidados com privacidade e evidências

Os registros do CRM podem conter dados pessoais, informações de contato, preferências de comunicação e dados relacionados a atendimentos.

Para documentar a implementação no GitHub:
- não publicar nomes, e-mails, telefones, WhatsApp ou datas de nascimento reais;
- não publicar RG, CPF, endereço residencial ou documentos;
- não publicar histórico clínico, procedimentos individualizados ou valores associados a pacientes;
- não anexar a planilha completa de contatos;
- não publicar exportações de empresas com dados cadastrais restritos;
- não expor credenciais, tokens ou links administrativos;
- utilizar registros de teste ou capturas anonimizadas;
- restringir o acesso às informações completas aos usuários autorizados.

## 19. Evidências relacionadas

Registros utilizados:
- **13/05/2026 — [Implementação HUBSPOT] Dra Luiza Lopes & Hal Company:** revisão de contatos importados, dados cadastrais, planilha de referência, fotos, assinaturas e indicação.
- **20/07/2026 — [Validação de estrutura] Dra Luiza Lopes & Hal Company:** tipo de contato, ciclo de vida, status do lead, empresas, associações, enriquecimento de dados e permissões.
- **28/07/2026 — [Sync] Dra Luiza & Hal Company:** validação de propriedades nativas e personalizadas, origem, tipo de contato e campos relacionados a procedimentos e consultas.
- **09/10/2026 — [Treinamento Receitas Médicas] Dra Luiza & Hal Company:** visualização dos rótulos e negócios associados aos contatos.

As gravações completas permanecem no ambiente autorizado de Teams/SharePoint. O GitHub deve conter somente capturas aprovadas e anonimizadas.

## 20. Síntese

A estrutura de CRM apresentada no projeto utilizou registros de contatos e empresas para centralizar informações e organizar o relacionamento da clínica com leads, pacientes, fornecedores, parceiros e funcionários.

As reuniões demonstraram a criação e validação de propriedades personalizadas, incluindo tipo de contato, origem, classificação do ciclo de vida e status do lead. Também foram revisados dados cadastrais, campos de consulta, informações empresariais, associações entre pessoas e organizações, preferências de comunicação e visualização dos negócios relacionados ao contato.

O enriquecimento de empresas foi apresentado como ferramenta auxiliar, com orientação para revisar as informações sugeridas antes de utilizá-las. A planilha de referência foi utilizada para conferir a base importada, sem sincronização automática com o CRM.

As gravações comprovam a apresentação e validação dessas estruturas em datas específicas, mas não fornecem um inventário completo e atualizado de todas as propriedades, visualizações, permissões e associações atualmente existentes. Esses elementos devem ser conferidos no ambiente vigente antes de serem descritos como definitivamente ativos.