# Automações e Workflows Relacionados ao Marketing

## 1. Objetivo

Este documento registra as automações e os workflows do ambiente HubSpot que foram apresentados durante o projeto e que possuem relação com captação, comunicação, relacionamento, reativação e acompanhamento de contatos da Clínica Dra. Luiza Lopes.

O inventário foi elaborado a partir das reuniões de 13/05/2026, 25/05/2026, 05/08/2026, 06/08/2026 e 09/10/2026, além das sessões de treinamento de modelos de mensagens.

É importante distinguir:
- automações demonstradas como existentes;
- fluxos testados durante reuniões;
- modelos de mensagem que servem como conteúdo enviado por workflows;
- processos que exigem atualização manual da equipe;
- ideias de automação que foram discutidas, mas não comprovadas como ativadas;
- fluxos operacionais de CRM, financeiro ou estoque, que não devem ser atribuídos automaticamente à frente de Marketing.

O nome técnico exato, o ID, o gatilho completo, as condições e todas as ações de cada workflow deverão ser confirmados diretamente na configuração atual do HubSpot. Quando a gravação não apresenta esses detalhes, o documento registra somente o comportamento explicado.

## 2. Contexto e delimitação

A frente de Marketing Hub Pro foi utilizada para apoiar a comunicação, a organização de contatos, campanhas e atividades de relacionamento. Entretanto, os fluxos apresentados no ambiente HubSpot também dependiam de propriedades e negócios do CRM.

Por isso, este inventário utiliza a expressão **automações relacionadas ao marketing e ao relacionamento**. Isso não significa que todos os workflows estejam configurados exclusivamente dentro de uma ferramenta ou de um único Hub.

Os processos de contas a pagar, contas a receber e controle de estoque são documentados em arquivos próprios. Eles aparecem neste documento apenas quando necessário para delimitar o escopo.

## 3. Modelos de mensagem e integração com a Meta

### 3.1 Modelos utilitários de WhatsApp

Na reunião de implementação de 13/05/2026, foi demonstrado o uso de modelos de mensagem do WhatsApp criados no ambiente da Meta e integrados ao HubSpot.

A gravação explicou que:
- os modelos eram criados e administrados no ambiente Meta Business;
- após publicação e aprovação, ficavam disponíveis na área de modelos de mensagem do HubSpot;
- o HubSpot permitia selecionar o modelo publicado e preencher variáveis com propriedades do contato;
- os modelos podiam ser utilizados por workflows para disparar mensagens automaticamente;
- também poderiam ser copiados e enviados manualmente quando não houvesse uso de automação.

Entre as variáveis demonstradas estavam:
- nome do contato;
- data e horário da consulta;
- profissional responsável.

### 3.2 Categoria e aprovação

Na demonstração de criação, foi selecionada a categoria de mensagem **Utilidade**, em vez de Marketing, para modelos de lembretes e informações de atendimento.

A reunião registra que os modelos eram submetidos à análise/aprovação da Meta. O envio de uma mensagem dependia da disponibilidade do modelo publicado e da integração com o HubSpot.

A existência de um modelo na biblioteca não comprova, por si só, que um workflow específico esteja ativo ou que todas as mensagens tenham sido efetivamente enviadas.

### 3.3 Modelos demonstrados

Os exemplos discutidos incluíam:
- lembrete de consulta;
- confirmação de consulta;
- reagendamento;
- lembrete de protocolo;
- mensagens de acompanhamento e pós-consulta;
- pesquisa de satisfação.

Os nomes acima descrevem finalidades de mensagens apresentadas. Não são necessariamente os nomes técnicos dos workflows.

## 4. Automação de origem e classificação inicial de contatos

### 4.1 Comportamento demonstrado

Nas reuniões de 13/05/2026, 25/05/2026 e 16/06/2026, foi explicado e demonstrado que o preenchimento de formulário do site ou a interação pelo chatbot podia gerar um contato no CRM e preencher automaticamente informações iniciais.

Os comportamentos relatados incluíam:
- criação automática do contato a partir do envio;
- identificação da origem como Formulário ou Chatbot, conforme o canal;
- classificação inicial como Novo contato;
- status inicial do lead como Novo, conforme a estrutura explicada à equipe.

### 4.2 Ações que continuavam manuais

A automação não substituía o trabalho da recepção. A equipe ainda deveria:
- conferir os dados enviados;
- verificar telefone e e-mail;
- identificar se a pessoa já era paciente;
- atualizar tipo de contato e ciclo de vida quando necessário;
- registrar interesse e procedimento;
- atribuir o proprietário do contato;
- prosseguir com a qualificação e o atendimento.

### 4.3 Situação documentada

**Classificação:** comportamento demonstrado e testado em cenário de formulário e chatbot.

**Limite:** as gravações descrevem o comportamento apresentado nas reuniões. A configuração atual e o funcionamento de todos os formulários e canais devem ser validados na conta vigente.

## 5. Automações de acompanhamento e reativação de pacientes

### 5.1 Listas e fluxos relacionados

Na reunião de 13/05/2026, foi apresentada a área de análise de segmentos. A tela indicava quatro automações relacionadas a listas e processos de acompanhamento, mencionadas principalmente em relação a pacientes ativos e reativação de pacientes.

Na mesma reunião, foram demonstradas listas de reativação com referências a períodos de 30, 60 e 120 dias.

A reunião de 25/05/2026 mencionou um fluxo de acompanhamento de pacientes com tentativas em períodos intermediários e uma tentativa final associada a 120 dias.

### 5.2 Alteração para paciente inativo

A explicação registrada em 25/05/2026 foi que, após a última tentativa de contato do fluxo de reativação, se o paciente não demonstrasse interesse, a situação poderia ser atualizada automaticamente para Paciente inativo.

A gravação apresenta a atualização de status como parte do comportamento do fluxo, mas não detalha todos os gatilhos, mensagens, condições e prazos intermediários.

### 5.3 Limites de documentação

A evidência permite afirmar que:
- existiam listas e automações associadas ao acompanhamento e à reativação;
- foram mencionadas referências de 30, 60 e 120 dias;
- a tentativa de 120 dias foi descrita como última tentativa;
- a atualização para paciente inativo foi apresentada como automática quando o contato não demonstrasse interesse.

Não é possível reconstruir pelas transcrições os nomes técnicos dos quatro workflows, suas condições completas, o texto de cada mensagem ou todas as regras de inscrição e reinscrição.

**Classificação:** automações apresentadas como existentes no ambiente em maio de 2026.

**Validação necessária:** conferir diretamente a configuração atual, a cadência exata e o histórico de execução antes de descrever os fluxos como ativos hoje.

## 6. Lembrete automático de consulta

### 6.1 Gatilho e comportamento apresentado

Nos treinamentos de 25/05/2026 e 05/08/2026, foi explicado que o status da consulta e a data agendada eram utilizados para controlar o envio de mensagens de lembrete.

O comportamento apresentado foi:
1. a equipe registra a consulta e define o status como Agendado;
2. o workflow utiliza a data e o horário da consulta;
3. a mensagem de lembrete é enviada automaticamente um dia antes da consulta;
4. o paciente recebe opções para confirmar ou solicitar reagendamento.

O modelo de mensagem utilizava variáveis para personalizar nome, data/horário e profissional responsável.

### 6.2 Confirmação automática

Quando o paciente selecionava o botão **Confirmar consulta**, o status da consulta era atualizado automaticamente para Confirmado.

O treinamento explicou que uma resposta digitada livremente, uma reação ou uma confirmação por outro canal não necessariamente alterava o status. Nesses casos, a equipe deveria atualizar o registro manualmente.

### 6.3 Reagendamento

O botão de reagendamento abria a conversa para a equipe tratar uma nova data. A transcrição de 25/05/2026 esclarece que o clique, por si só, não atualizava a propriedade para Reagendada.

Depois de combinar e confirmar a nova data com o paciente, a equipe deveria atualizar manualmente o registro.

### 6.4 Cuidados operacionais

No treinamento de 05/08/2026, foi reforçado que, antes de alterar o status para Agendado ou Reagendada, a equipe deveria conferir a data, o horário, o profissional e a disponibilidade com o paciente.

A gravação também mostra a orientação para limpar ou revisar propriedades anteriores de data e status antes de iniciar um novo agendamento, evitando que informações antigas acionassem mensagens fora de contexto.

**Classificação:** fluxo demonstrado e utilizado em exemplos de treinamento.

**Validação necessária:** confirmar o gatilho atual, o horário de envio, o modelo publicado, as permissões do contato e o histórico de execução.

## 7. Mensagem automática após reagendamento

Na reunião de 05/08/2026, foi explicado que a alteração manual do status para Reagendada, após a confirmação de uma nova data com o paciente, podia disparar uma mensagem de WhatsApp imediatamente.

A equipe foi orientada a não selecionar esse status enquanto ainda estivesse aguardando resposta do paciente ou apenas oferecendo opções de horário.

A gravação registra a preocupação de evitar mensagens enviadas antes de a nova data estar efetivamente combinada.

**Classificação:** comportamento apresentado em treinamento.

**Limite:** a transcrição não apresenta o nome técnico do workflow nem a totalidade das condições de envio. A situação atual deve ser verificada no ambiente.

## 8. Mensagem após falta à consulta

### 8.1 Atualização manual do status

Nos treinamentos de 25/05/2026 e 05/08/2026, foi explicado que a equipe deveria identificar a falta e alterar manualmente o status da consulta para Faltou.

A gravação de 25/05 esclarece que o status de falta não era alterado automaticamente, justamente para evitar classificar incorretamente um paciente que ainda poderia comparecer.

### 8.2 Mensagem de reagendamento

Depois que a equipe altera manualmente o status para Faltou, o fluxo apresentado envia uma mensagem solicitando que o paciente informe se deseja reagendar.

Se o paciente não reagendar, a orientação foi manter o status Faltou para preservar o histórico e informar a equipe responsável.

**Classificação:** fluxo demonstrado em treinamento; alteração inicial do status é manual e o envio da mensagem ocorre após essa ação.

## 9. Atualização de consulta após conclusão do procedimento

### 9.1 Conclusão do procedimento

No treinamento de 25/05/2026, foi demonstrado que, quando a equipe concluía o registro do procedimento como realizado, o sistema atualizava automaticamente o status da consulta para Realizado.

O treinamento de 05/08/2026 explicou a relação operacional: após a realização do procedimento, a equipe registrava o pagamento e finalizava o negócio/procedimento. A atualização do status da consulta era realizada pelo fluxo.

### 9.2 Disparo de pesquisa de satisfação

As gravações explicaram o envio de uma pesquisa de satisfação aproximadamente uma hora após o procedimento ser registrado como realizado.

O paciente recebia uma mensagem com opções de avaliação, incluindo Excelente, Bom e Pode melhorar.

### 9.3 Mensagem de pós-consulta

O intervalo da mensagem de pós-consulta variou entre as reuniões:
- em 25/05/2026, foi explicado o envio no dia seguinte;
- em 05/08/2026, foi apresentada a rotina com envio dois dias depois.

Na reunião de 05/08, foi identificada uma situação em que a equipe demorava para concluir o registro do procedimento. Se o status fosse atualizado somente depois do intervalo de dois dias, a pesquisa e o pós-consulta poderiam ser enviados juntos. O responsável pelo projeto apontou que esse resultado deveria ser evitado, pois seriam duas mensagens diferentes no mesmo momento.

**Classificação:** atualização do status, pesquisa e pós-consulta demonstrados como fluxos existentes nas reuniões.

**Validação necessária:** conferir no HubSpot os atrasos atualmente configurados e os critérios que impedem o envio simultâneo ou duplicado.

## 10. Resposta à pesquisa de satisfação

### 10.1 Resposta positiva

Na reunião de 05/08/2026, foi demonstrado um exemplo em que o paciente selecionou a opção Excelente.

Após a resposta positiva, a gravação mostra o envio de uma mensagem de agradecimento e um convite para avaliar a clínica no Google.

Também foi explicado que a resposta da pesquisa atualizava automaticamente a propriedade de satisfação correspondente no registro do contato.

### 10.2 Situação de outras respostas

A reunião menciona as opções Excelente, Bom e Pode melhorar e apresenta o acompanhamento das respostas. Porém, as transcrições consultadas não descrevem com o mesmo nível de detalhe todas as ações associadas a cada uma das opções.

Por isso, este documento não inventa mensagens, tarefas ou encaminhamentos para as respostas Bom e Pode melhorar.

### 10.3 Problema no link de avaliação

Na reunião de 09/10/2026, a equipe informou que pacientes estavam tendo dificuldade ao abrir o link de avaliação em dispositivos móveis. O endereço foi identificado para conferência e correção.

A transcrição não comprova a correção posterior. O link deve ser testado na configuração vigente e em um dispositivo móvel antes de considerar esse fluxo integralmente validado.

## 11. Conclusão de tratamento por protocolo

No treinamento de 05/08/2026, foi apresentada uma regra relacionada à conclusão de protocolos com múltiplas sessões.

A explicação foi que, quando o tratamento estivesse marcado como Finalizado e a quantidade de sessões restantes estivesse em zero, o fluxo poderia enviar uma mensagem de conclusão, agradecendo pela finalização do tratamento.

A equipe recebeu orientação para registrar corretamente a quantidade de sessões e o estado do tratamento. O preenchimento incorreto poderia disparar a mensagem de conclusão antes do término real.

**Classificação:** lógica e comportamento demonstrados no treinamento.

**Validação necessária:** conferir as condições atuais, os campos utilizados e se a mensagem continua ativa.

## 12. Modelos de WhatsApp não equivalem a workflows

As gravações de 13/05/2026 e 03/06/2026 demonstraram a criação e edição de modelos de mensagens utilitárias no ambiente da Meta, integrados ao HubSpot.

Um modelo publicado é o conteúdo da mensagem. O workflow é a lógica que determina quando aquela mensagem deve ser enviada.

Essa distinção é importante:
- modelo publicado não prova que exista um workflow ativo;
- workflow configurado não garante o envio se o contato não tiver telefone válido ou assinatura de comunicação adequada;
- mensagens também podiam ser copiadas e enviadas manualmente, sem execução de workflow.

Durante os treinamentos, a equipe foi orientada a conferir o telefone e as assinaturas de comunicação do contato antes do envio de mensagens pelo WhatsApp ou e-mail.

## 13. Automação de aniversário — discutida, não ativada

Na reunião de 13/05/2026, foram demonstradas listas de aniversariantes organizadas por mês.

A clínica perguntou se uma mensagem de aniversário poderia ser enviada automaticamente. A explicação foi que seria necessário criar um modelo específico de mensagem e um workflow associado à lista de aniversariantes.

O responsável pelo projeto recomendou não ativar o envio naquele momento, porque a lista mensal utilizava a data de nascimento e podia incluir pessoas que ainda não eram pacientes.

A equipe deveria primeiro identificar corretamente quem era paciente e quem era apenas um contato.

**Classificação:** ideia discutida e não recomendada para ativação naquele encontro.

Não há evidência nas gravações consultadas de que a automação de aniversário tenha sido posteriormente criada, aprovada ou publicada.

## 14. Agente de inteligência artificial para WhatsApp

Na reunião de 26/06/2026, foi apresentado um agente de inteligência artificial para atendimento pelo WhatsApp.

O recurso estava em fase de testes. Foram relatadas situações em que a resposta automática poderia se sobrepor à interação humana, sendo discutida a necessidade de permitir que o atendente assumisse a conversa e interrompesse a resposta automática.

**Classificação:** recurso em teste, não considerado workflow concluído ou implantação final.

A gravação não comprova estabilidade, aprovação final ou operação contínua do agente. A situação posterior precisa ser confirmada antes de registrá-lo como ativo.

## 15. Workflows financeiros e outros processos fora do escopo deste inventário

Na reunião de 09/10/2026, foram apresentados workflows organizados em pastas do ambiente HubSpot, incluindo:
- marcação de faturas vencidas em Contas a Pagar;
- liquidação de pagamentos de vendas em Contas a Receber;
- atualização de consulta para Realizado após fechamento de procedimento;
- outros fluxos de contatos, procedimentos e estoque.

Esses processos são documentados nos arquivos próprios de controle financeiro, estoque, CRM e atendimento. Não devem ser descritos como automações exclusivamente de marketing.

Referências:
- documentacao/09-automacoes-e-workflows.md;
- documentacao/10-controle-de-estoque.md;
- documentacao/11-controle-financeiro.md;
- documentacao/08-crm-e-processos-comerciais.md.

## 16. Inventário resumido das automações documentadas

| Automação ou processo | Gatilho/condição apresentada | Ação descrita | Situação sustentada pelas evidências |
|---|---|---|---|
| Criação e classificação inicial por formulário/chatbot | Envio de formulário ou entrada pelo chatbot | Cria contato e identifica a origem; classifica como novo contato | Demonstrado e testado em reuniões |
| Reativação de pacientes | Critérios e períodos de acompanhamento, mencionados como 30, 60 e 120 dias | Envia tentativas de contato e pode alterar situação para paciente inativo após a última tentativa | Apresentado como existente; detalhes completos pendentes |
| Lembrete de consulta | Consulta com status Agendado e data futura | Envia lembrete um dia antes | Demonstrado em treinamento |
| Confirmação de consulta | Clique no botão Confirmar consulta | Atualiza status para Confirmado | Demonstrado em treinamento |
| Reagendamento | Atualização manual para Reagendada, após confirmação da nova data | Dispara mensagem de reagendamento | Demonstrado em treinamento |
| Falta à consulta | Equipe altera manualmente status para Faltou | Envia mensagem perguntando se deseja reagendar | Demonstrado em treinamento |
| Conclusão de procedimento | Procedimento fechado como Realizado | Atualiza consulta para Realizado | Demonstrado em treinamento |
| Pesquisa de satisfação | Consulta/procedimento marcado como Realizado | Envia pesquisa aproximadamente uma hora depois | Demonstrado em treinamento |
| Pós-consulta | Fluxo associado à conclusão do atendimento | Envia mensagem posterior; prazo descrito como um dia em maio e dois dias em agosto | Demonstrado, com diferença de prazo entre registros |
| Resposta Excelente | Paciente responde Excelente na pesquisa | Envia agradecimento e convite para avaliação no Google; atualiza propriedade | Demonstrado em treinamento |
| Conclusão de protocolo | Tratamento Finalizado e sessões restantes iguais a zero | Envia mensagem de conclusão do tratamento | Regra demonstrada em treinamento |
| Aniversário | Lista baseada em data de nascimento | Modelo e workflow foram discutidos, mas não recomendados para ativação naquele momento | Não comprovado como ativado |
| Agente de IA para WhatsApp | Interação no canal de WhatsApp | Resposta automatizada em teste | Não comprovado como implantação concluída |

A tabela representa o inventário que pode ser reconstruído das gravações, não uma exportação atual de todos os workflows da conta.

## 17. Pontos de validação técnica no ambiente atual

Para completar o inventário técnico, cada workflow deve ser conferido diretamente na área de automações do HubSpot. Para cada fluxo, registrar:

1. nome exato;
2. ID ou endereço interno, se disponível;
3. objeto associado;
4. gatilho de inscrição;
5. filtros e critérios;
6. ações executadas;
7. atrasos e intervalos;
8. regras de reinscrição;
9. modelo de mensagem utilizado;
10. status atual de publicação;
11. histórico recente de execução;
12. resultados de teste e erros.

Os testes devem utilizar contatos de teste ou dados anonimizados. Não executar envios em massa para pacientes reais apenas para produzir evidência acadêmica.

## 18. Privacidade, assinaturas e segurança das comunicações

Os treinamentos ressaltaram a necessidade de conferir as assinaturas e preferências de comunicação antes de utilizar e-mail marketing ou mensagens pelo WhatsApp.

Para evidências públicas:
- não publicar nomes, telefones e e-mails de pacientes;
- não expor conteúdo de conversas privadas;
- não publicar listas completas de contatos;
- não incluir credenciais, tokens, links administrativos ou dados de acesso;
- não divulgar dados clínicos ou financeiros individualizados;
- utilizar capturas anonimizadas e dados de teste.

A assinatura de comunicação deve ser conferida conforme o tipo de mensagem e a finalidade do contato. A existência de um registro no CRM não deve ser tratada como autorização irrestrita para qualquer campanha.

## 19. Evidências relacionadas

Registros principais utilizados:
- **13/05/2026 — [Implementação HUBSPOT] Dra Luiza Lopes & Hal Company:** modelos de WhatsApp, integração com Meta, listas e automações de acompanhamento.
- **25/05/2026 — [Platform Consulting] Criação de procedimentos e fluxo de atendimento:** status de consulta, mensagens de confirmação e reagendamento, pesquisa de satisfação e reativação.
- **05/08/2026 — [Treinamento] Dra Luiza Lopes & Hal Company:** assinaturas de comunicação, lembrete, confirmação, falta, pesquisa de satisfação, pós-consulta e conclusão de protocolo.
- **26/06/2026 — [Encerramento do Projeto] Marketing Pro:** agente de inteligência artificial para WhatsApp em fase de testes.
- **09/10/2026 — [Treinamento Receitas Médicas] Dra Luiza & Hal Company:** apresentação da organização de workflows, identificação de fluxos financeiros e relato de erro no link de avaliação.

As gravações completas permanecem no ambiente autorizado de Teams/SharePoint. O GitHub deve conter somente capturas autorizadas e anonimizadas.

## 20. Síntese

As gravações documentam automações de comunicação e relacionamento integradas aos processos de formulário, chatbot, agendamento, confirmação, reagendamento, falta, conclusão de procedimento, pesquisa de satisfação, pós-consulta, reativação e conclusão de protocolos.

Os modelos de WhatsApp eram criados no ambiente da Meta e integrados ao HubSpot; os workflows determinavam quando os modelos seriam utilizados. Algumas etapas dependiam de atualização manual da equipe, como registrar reagendamento, cancelamento e falta, confirmar dados e conferir as assinaturas de comunicação.

Também foram identificadas limitações e situações que exigem validação, como a variação do prazo da mensagem de pós-consulta entre maio e agosto, o envio simultâneo de pesquisa e pós-consulta quando a conclusão era registrada com atraso, o erro relatado no link de avaliação em dispositivos móveis, e o agente de IA ainda em teste em junho.

A automação de aniversário foi discutida, mas não recomendada para ativação naquele momento, e não há comprovação de implantação posterior. Por isso, este documento registra o comportamento demonstrado e as pendências de conferência, sem afirmar que todos os workflows estejam ativos e funcionando atualmente.