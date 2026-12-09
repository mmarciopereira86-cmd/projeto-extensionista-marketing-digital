# 08 — CRM e Processos Comerciais

## 1. Objetivo

Este documento descreve a organização do CRM e dos processos comerciais apresentados durante o projeto da Clínica Dra. Luiza Lopes. O foco está na classificação dos contatos, no acompanhamento da jornada comercial, nos dados associados aos registros e na organização de negócios por meio de pipelines.

A solução confirmada para a frente de CRM e processos comerciais foi o **HubSpot Sales Hub Starter**. As reuniões e os treinamentos também apresentaram recursos do ambiente HubSpot relacionados a contatos, caixa de entrada, comunicação, negócios, visualizações e automações.

A descrição considera principalmente os treinamentos realizados em 05/08/2026 e 06/08/2026 e a reunião de 09/10/2026. Os exemplos reais exibidos durante essas reuniões não são reproduzidos neste documento, para preservar a privacidade de pacientes e da equipe.

## 2. Organização dos contatos no CRM

### 2.1 Classificação do tipo de contato

No treinamento de 05/08/2026, foi apresentada a classificação dos registros para evitar que todos os contatos fossem tratados da mesma forma.

A orientação demonstrada diferenciava:
- **Lead:** pessoa que entrou na base e ainda não se tornou paciente;
- **Paciente:** pessoa que já passou a ser atendida pela clínica;
- **Fornecedor, parceiro ou funcionário:** outros tipos de relacionamento que não devem ser classificados automaticamente como lead ou paciente.

Essa classificação ajuda a equipe a identificar a natureza do relacionamento registrado no CRM e a evitar que contatos operacionais ou comerciais sejam tratados como potenciais pacientes.

### 2.2 Origem do contato e indicação

Também foi demonstrada a propriedade de origem do contato, utilizada para registrar de onde veio o relacionamento. Entre os exemplos citados no treinamento estavam chatbot, ligação, formulário, e-mail e Google.

A reunião orientou o uso do campo de indicação: quando a pessoa que indicou já existe como contato no CRM e a relação pode ser associada ao registro existente, não seria necessário duplicar a informação em outro campo de texto. O preenchimento manual da indicação seria utilizado quando a pessoa que indicou não estivesse previamente cadastrada.

### 2.3 Fase do ciclo de vida e status do lead

O treinamento de 05/08/2026 diferenciou a fase do ciclo de vida do contato e o status comercial do lead.

A explicação apresentada foi:
- a **fase do ciclo de vida** informa a situação mais ampla do relacionamento, incluindo a distinção entre paciente ativo e paciente inativo;
- o **status do lead** acompanha o andamento comercial do contato até que ele se torne paciente ou seja considerado perdido.

Na demonstração, a jornada comercial foi explicada com etapas como novo contato, tentativa de contato/conversa, atendimento pelo WhatsApp, agendamento e perda quando não há conversão ou interesse.

A reunião também discutiu a classificação de pacientes inativos. A equipe comentou que o intervalo de retorno depende do procedimento realizado, mencionando que alguns tratamentos possuem ciclos mais longos. Por isso, não se estabelece neste documento um prazo universal para classificar alguém como inativo: o critério precisa respeitar a rotina e a recorrência dos serviços da clínica.

## 3. Propriedades e informações associadas aos contatos

Os treinamentos apresentaram propriedades utilizadas para registrar informações de relacionamento, interesse e atendimento.

Entre os campos discutidos estavam:
- origem do contato;
- pessoa que realizou a indicação, quando aplicável;
- tipo de contato;
- fase do ciclo de vida;
- status do lead;
- procedimento de interesse;
- quantidade de sessões;
- situação do tratamento;
- data e horário de consulta;
- profissional responsável.

No treinamento de 05/08/2026, foi demonstrada a possibilidade de selecionar mais de um procedimento de interesse. Também foi explicado que, quando houver protocolos com mais de uma sessão, a equipe deve informar a quantidade correspondente e atualizar a situação do tratamento conforme o processo apresentado.

### 3.1 Limitação identificada no registro de múltiplos procedimentos

Durante o mesmo treinamento, a clínica apresentou um cenário em que um contato poderia realizar mais de um procedimento no mesmo dia, com profissionais diferentes e horários distintos.

A configuração apresentada permitia registrar mais de um procedimento e mais de um profissional, mas a associação entre cada procedimento específico e seu respectivo profissional/horário não ficava suficientemente clara na visualização demonstrada.

Foi discutida a necessidade de uma propriedade adicional ou de uma estrutura complementar para registrar essa relação de forma mais precisa. A transcrição comprova que a necessidade foi identificada e discutida; não comprova, por si só, que a alteração tenha sido implementada posteriormente.

## 4. Preferências e permissões de comunicação no cadastro

No treinamento de 05/08/2026, também foram demonstradas as preferências de comunicação associadas ao contato, incluindo opções de assinatura para e-mail e WhatsApp.

Foram explicadas categorias distintas para comunicações informativas e promocionais, bem como a consulta ao histórico de alterações das preferências. A equipe recebeu orientação sobre a necessidade de verificar o canal e a situação de assinatura antes de utilizar o contato em comunicações.

A reunião também demonstrou como atualizar as preferências de comunicação de um registro e como o próprio destinatário poderia gerenciar ou cancelar determinados recebimentos.

Este documento registra a orientação operacional observada no CRM. A descrição das campanhas, listas e atividades de marketing está detalhada em `documentacao/07-marketing-digital.md`. Não se apresenta aqui uma auditoria jurídica ou uma validação integral de conformidade dos cadastros.

## 5. Acompanhamento de contatos e histórico de relacionamento

Os treinamentos de junho e agosto apresentaram formas de consultar informações associadas aos contatos, incluindo interações por canais digitais, formulários e atividades de comunicação.

Na demonstração de 06/08/2026, foi apresentada uma área de acompanhamento com informações relacionadas a:
- visitas registradas ao site;
- quantidade de visitas e páginas consultadas;
- envio de formulários;
- origem identificada para o contato;
- atividades de e-mail marketing;
- pontuação de leads apresentada no ambiente.

Também foi demonstrada a consulta do histórico de conversas e das interações vinculadas ao contato, incluindo o acesso à caixa de entrada do HubSpot.

Esses recursos foram apresentados como formas de reunir informações de relacionamento em um mesmo registro. Os dados individuais exibidos na reunião não são reproduzidos neste repositório.

## 6. Caixa de entrada e atendimento por WhatsApp

Os treinamentos de junho e agosto demonstraram o uso da caixa de entrada do HubSpot para consultar conversas e interações de WhatsApp.

Os registros abordaram:
- acesso à caixa de entrada;
- consulta e continuidade das conversas;
- visualização do histórico vinculado ao contato;
- utilização de modelos de mensagens;
- associação entre o contato e as informações de atendimento.

A reunião de 06/08/2026 também apresentou o acesso ao histórico da conversa a partir da ficha do contato, evitando que a equipe precisasse procurar manualmente a conversa em diferentes locais.

Os modelos de mensagens e a preparação de campanhas de comunicação são descritos com mais detalhes em `documentacao/07-marketing-digital.md`.

## 7. Pipelines de negócios apresentados

### 7.1 Visão geral

Na reunião de 09/10/2026, foram apresentados quatro pipelines de negócios no ambiente HubSpot:

1. Procedimentos;
2. Protocolos;
3. Contas a pagar;
4. Contas a receber.

A distinção explicada durante o treinamento foi que procedimentos representavam serviços sem recorrência, enquanto protocolos estavam relacionados a tratamentos com sessões ou etapas recorrentes. Contas a pagar foram apresentadas para o acompanhamento de despesas com fornecedores, e contas a receber para o acompanhamento de valores a receber, incluindo pagamentos associados a vendas parceladas.

### 7.2 Pipeline de procedimentos

O pipeline de procedimentos foi apresentado para acompanhar negócios relacionados a procedimentos realizados pela clínica que não foram classificados como protocolos recorrentes.

A estrutura permite organizar os registros em etapas e acompanhar a situação do negócio. Na reunião, também foi demonstrada uma automação que atualizava o status do procedimento quando o negócio era fechado como consulta realizada.

Os nomes exatos das etapas e as regras completas de movimentação deverão ser registrados em `solucoes/sales-hub-starter/pipelines.md` após conferência da configuração atual.

### 7.3 Pipeline de protocolos

O pipeline de protocolos foi apresentado para organizar tratamentos recorrentes, com mais de uma sessão ou etapa de acompanhamento.

O treinamento relacionou o protocolo às informações de quantidade de sessões e ao acompanhamento das parcelas ou recebimentos correspondentes. A equipe também discutiu a necessidade de simplificar o lançamento de parcelas associadas a procedimentos e protocolos parcelados.

### 7.4 Pipeline de contas a pagar

O pipeline de contas a pagar foi apresentado para organizar compromissos financeiros relacionados a fornecedores e faturas.

Na reunião de 09/10/2026, foi demonstrado um workflow associado à identificação de faturas vencidas e à atualização de sua situação. O processo e seus campos serão descritos com mais profundidade em `processos/contas-a-pagar.md`.

### 7.5 Pipeline de contas a receber

O pipeline de contas a receber foi apresentado para acompanhar pagamentos de vendas e valores a receber. O treinamento explicou sua relação com registros de procedimentos e protocolos, incluindo parcelamentos.

Foram demonstradas duas visualizações para filtrar registros parcelados por período, com foco no acompanhamento dos lançamentos do dia ou do mês. Na reunião, a integrante da equipe informou que ainda começaria a utilizar a rotina de lançamentos, embora já tivesse visualizado as novas visualizações.

A reunião também apresentou um workflow de liquidação de pagamentos de vendas. Os relatórios financeiros foram consultados durante o encontro, mas uma das visualizações não apresentou todos os valores esperados naquele momento, o que motivou uma conferência adicional. Por isso, os relatórios não são tratados como integralmente validados apenas com base nessa reunião.

## 8. Associação e identificação de registros

Na apresentação de 09/10/2026, foi demonstrado que os negócios podiam ser associados a contatos e que o HubSpot exibia rótulos para diferenciar registros relacionados a pacientes, procedimentos, protocolos e contas a receber.

Foi explicado que parte desses rótulos era atribuída automaticamente no ambiente, facilitando a identificação do tipo de negócio associado ao contato.

A documentação registra o comportamento demonstrado, sem reproduzir nomes, valores ou dados financeiros dos registros reais utilizados como exemplo.

## 9. Visualizações e rotinas de acompanhamento

A reunião de 09/10/2026 mostrou duas visualizações criadas para facilitar a consulta de lançamentos parcelados por período.

O objetivo apresentado foi permitir que a equipe localizasse registros relacionados a parcelas do dia ou do mês, reduzindo a necessidade de localizar cada negócio individualmente.

A integrante da equipe confirmou que havia visto as visualizações, mas informou que ainda começaria a realizar os lançamentos pela rotina apresentada. Assim, a criação e a apresentação das visualizações estão documentadas, enquanto o uso continuado pela equipe não é afirmado como validado naquela reunião.

## 10. Automações relacionadas aos processos comerciais

Na reunião de 09/10/2026 foram apresentados workflows organizados em pastas relacionadas a contas a pagar, contas a receber e procedimentos.

Entre os exemplos explicados estavam:
- atualização da situação de faturas vencidas no processo de contas a pagar;
- liquidação ou atualização de pagamentos de vendas no processo de contas a receber;
- atualização do status de um procedimento quando o negócio fosse fechado como consulta realizada.

A mesma reunião tratou da solicitação para criar automaticamente os registros de parcelas quando um procedimento ou protocolo fosse parcelado. Foi discutida uma alternativa baseada no preenchimento de propriedades como forma de pagamento, condição, quantidade e valor da parcela.

O responsável pelo projeto relatou uma limitação da licença para cenários com maior quantidade de parcelas e informou que precisaria realizar novos testes. A validação da automação para todos os cenários de parcelamento não é comprovada pela transcrição.

O inventário detalhado de gatilhos, condições e ações deve ser complementado em `documentacao/09-automacoes-e-workflows.md` e nos documentos dos processos correspondentes.

## 11. Processos relacionados, mas documentados separadamente

Na reunião de 09/10/2026 também foram apresentados dois pipelines relacionados à movimentação de estoque: entrada e saída.

Embora tenham sido demonstrados no mesmo ambiente HubSpot, esses pipelines pertencem ao processo operacional de controle de estoque e são descritos separadamente em `documentacao/10-controle-de-estoque.md` e `processos/controle-de-estoque.md`.

Da mesma forma, receitas médicas e demais rotinas operacionais são tratadas em seus documentos próprios. A presença de um processo no ambiente HubSpot não significa que ele seja, por definição, uma etapa do funil comercial.

## 12. Cronologia das atividades de CRM e processos comerciais

| Data | Registro | Conteúdo relacionado ao CRM e aos processos comerciais |
|---|---|---|
| 16/06/2026 | Treinamento de atendimento e CRM | Demonstração de formulários, criação de contatos, caixa de entrada e conversas |
| 18/06/2026 | Treinamento de CRM e WhatsApp | Orientação sobre registros e utilização da caixa de entrada |
| 05/08/2026 | Treinamento de CRM | Classificação de contatos, origem, ciclo de vida, status do lead e propriedades de atendimento |
| 06/08/2026 | Treinamento HubSpot | Apresentação de acompanhamento, histórico de interações e pontuação de leads |
| 09/10/2026 | Treinamento de processos e negócios | Apresentação dos quatro pipelines, visualizações, associações, workflows e pendências |

As datas indicam os encontros em que os assuntos foram registrados. Não correspondem automaticamente à data de criação ou ativação de cada propriedade, pipeline ou automação.

## 13. Situação das funcionalidades documentadas

| Item | Evidência disponível | Situação que pode ser afirmada |
|---|---|---|
| Classificação de contatos | Treinamento de 05/08/2026 | Propriedades e critérios apresentados e orientados à equipe |
| Origem e indicação | Treinamento de 05/08/2026 | Campos e forma de utilização demonstrados |
| Ciclo de vida e status do lead | Treinamento de 05/08/2026 | Diferença e etapas apresentadas; critérios de inatividade dependem da rotina da clínica |
| Procedimentos de interesse e sessões | Treinamento de 05/08/2026 | Campos e utilização demonstrados; limitação de associação entre procedimento, profissional e horário identificada |
| Preferências de comunicação | Treinamento de 05/08/2026 | Consulta e atualização das preferências demonstradas |
| Caixa de entrada e histórico de WhatsApp | Treinamentos de junho e agosto | Recursos apresentados e orientados à equipe |
| Quatro pipelines de negócios | Treinamento de 09/10/2026 | Estruturas apresentadas e descritas à equipe |
| Visualizações de parcelamentos | Treinamento de 09/10/2026 | Duas visualizações apresentadas; uso contínuo ainda não confirmado naquele encontro |
| Workflows de processos comerciais | Treinamento de 09/10/2026 | Exemplos apresentados; inventário e testes individuais precisam ser complementados |
| Automação de criação de parcelas | Treinamento de 09/10/2026 | Alternativa discutida; validação para maiores quantidades de parcelas pendente |
| Relatórios financeiros | Treinamento de 09/10/2026 | Relatórios apresentados; inconsistência de exibição observada e conferência necessária |

## 14. Privacidade e proteção das informações

O CRM apresentado contém dados pessoais e informações relacionadas ao atendimento da clínica. Por isso, o repositório público não deve reproduzir:
- nomes, telefones, e-mails ou documentos de pacientes;
- dados clínicos, históricos de atendimento ou informações sobre tratamentos vinculadas a pessoas identificáveis;
- valores financeiros, parcelas ou informações de pagamento individualizadas;
- credenciais, links administrativos ou dados de acesso.

As capturas destinadas ao GitHub deverão utilizar registros fictícios/de teste ou ocultar completamente as informações identificáveis. Os exemplos reais utilizados durante as reuniões não devem ser copiados para a documentação pública.

## 15. Evidências relacionadas

As evidências de CRM e processos comerciais deverão ser organizadas em `evidencias/03-crm-e-vendas/`, com capturas autorizadas de:
- propriedades e classificações de contatos;
- origem e indicação;
- ciclo de vida e status do lead;
- visualizações do CRM;
- pipelines e etapas;
- associações entre contatos e negócios;
- visualizações de parcelamentos;
- workflows relacionados aos processos comerciais.

Registros utilizados na elaboração deste documento:
- **16/06/2026:** treinamento de fluxo de atendimento e CRM;
- **18/06/2026:** treinamento sobre CRM e WhatsApp;
- **05/08/2026:** “[Treinamento] Dra Luiza Lopes & Hal Company”;
- **06/08/2026:** “[Treinamento] Dra Luiza Lopes & Hal Company”;
- **09/10/2026:** “[Treinamento Receitas Médicas] Dra Luiza & Hal Company”.

As gravações completas permanecem no ambiente autorizado. O GitHub deverá conter somente capturas aprovadas e anonimizadas.

## 16. Síntese

Os registros do projeto mostram a utilização do CRM para organizar contatos, registrar origem e indicação, diferenciar leads e pacientes, acompanhar etapas de relacionamento e reunir informações associadas ao atendimento. Também foram demonstrados recursos de comunicação, histórico de interações e acompanhamento dos contatos.

Na reunião de 09/10/2026 foram apresentados quatro pipelines de negócios — procedimentos, protocolos, contas a pagar e contas a receber — além de visualizações para parcelamentos, associações entre registros e workflows relacionados aos processos comerciais. A reunião também registrou limitações e pontos ainda sujeitos a teste, especialmente a criação automática de parcelas em cenários com maior quantidade de pagamentos.

A documentação diferencia as estruturas apresentadas das rotinas cuja utilização ou validação ainda precisa ser confirmada. Os detalhes técnicos serão complementados nos arquivos próprios de soluções, automações e processos, sempre com proteção dos dados pessoais e financeiros da clínica.