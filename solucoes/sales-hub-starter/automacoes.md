# Automações do CRM e dos Processos Comerciais

## 1. Objetivo

Este documento registra as automações apresentadas no HubSpot que apoiam os registros de contatos, consultas, procedimentos, protocolos e processos financeiros da Clínica Dra. Luiza Lopes.

O conteúdo foi elaborado com base nas reuniões de 25/05/2026, 28/07/2026, 05/08/2026, 12/08/2026 e 09/10/2026.

O objetivo é separar:
- atualizações executadas automaticamente pelo HubSpot;
- alterações que dependem de ação manual da equipe;
- workflows que enviam mensagens e estão detalhados também na documentação de Marketing Hub Pro;
- automações financeiras demonstradas nos pipelines;
- funcionalidades apresentadas ou testadas cuja situação atual ainda precisa ser conferida.

A documentação não afirma que todos os fluxos permaneçam ativos ou inalterados atualmente. Os nomes técnicos completos, gatilhos, condições, atrasos, reinscrições e histórico de execução devem ser conferidos diretamente na conta.

## 2. Registros de referência

| Data | Registro | Conteúdo relacionado às automações |
|---|---|---|
| 25/05/2026 | [Platform Consulting] Criação de procedimentos e fluxo de atendimento | Atualização do status da consulta, datas de última consulta e retorno, pesquisa e acompanhamento |
| 28/07/2026 | [Sync] Dra Luiza & Hal Company | Organização dos workflows, acompanhamento da consulta, classificação de pacientes, rótulos e resumo de interações |
| 05/08/2026 | [Treinamento] Dra Luiza Lopes & Hal Company | Regras de agendamento, confirmação, reagendamento, falta, pesquisa e protocolo |
| 12/08/2026 | [Treinamento] Dra Luiza Lopes & Hal Company | Regras de utilização dos workflows e propriedades envolvidas |
| 09/10/2026 | [Treinamento Receitas Médicas] Dra Luiza & Hal Company | Organização das pastas de workflows, automações de contas a pagar, contas a receber e atualização de consulta |

## 3. Delimitação entre automações de CRM e automações de marketing

Alguns workflows atualizam propriedades do CRM e, ao mesmo tempo, enviam mensagens ao paciente. Por essa razão, existe uma relação entre Sales Hub Starter e Marketing Hub Pro.

Neste documento, o foco está nos gatilhos e nas atualizações de registros do CRM, nos procedimentos e nas etapas comerciais. Os modelos de WhatsApp, a preparação das mensagens e as regras de comunicação estão detalhados em:

- `solucoes/marketing-hub-pro/automacoes.md`;
- `solucoes/marketing-hub-pro/segmentacao-de-contatos.md`.

A existência de uma mensagem ou de um modelo na biblioteca não comprova, por si só, que um workflow esteja ativo. Da mesma forma, uma alteração manual de status pode ser o evento que inicia uma automação posterior.

## 4. Criação e classificação inicial de contatos

### 4.1 Entrada por formulário e chatbot

Nas reuniões de 16/06/2026 e 28/07/2026, foi demonstrado que o envio do formulário do site ou a entrada pelo chatbot criava o registro de contato no CRM e preenchia automaticamente a origem correspondente.

As origens automáticas mencionadas foram:
- Formulário, quando o registro era criado pelo formulário do site;
- Chatbot, quando a entrada ocorria pelo chatbot.

Na reunião de 25/05/2026, foi explicado que essas eram as informações iniciais que o sistema preenchia automaticamente. A identificação de outras origens, como indicação, presencial, ligação ou redes sociais, dependia de preenchimento manual pela equipe.

### 4.2 Classificação como novo contato

Também foi apresentado o preenchimento automático da fase do ciclo de vida como Novo contato para registros que chegavam pelo formulário ou chatbot.

A equipe ainda precisava:
- conferir os dados cadastrais;
- atribuir o proprietário do contato;
- verificar se a pessoa já era paciente;
- registrar o interesse;
- atualizar o tipo de contato e o status comercial conforme o atendimento avançasse.

**Situação documentada:** criação do contato, origem Formulário/Chatbot e classificação inicial como Novo contato foram demonstradas como automáticas nas reuniões consultadas.

## 5. Workflow de consulta agendada

### 5.1 Condições necessárias para o disparo

No treinamento de 12/08/2026, foi apresentada a regra de utilização do fluxo de consulta agendada.

Para que o workflow fosse acionado, o contato precisava:
- estar com o status da consulta como Agendado;
- possuir data e horário da consulta;
- possuir profissional responsável;
- possuir número de WhatsApp.

A gravação explicou que a ausência de qualquer uma dessas informações poderia impedir o envio do lembrete.

### 5.2 Ação e prazo

A ação demonstrada era enviar um lembrete automático de consulta pelo WhatsApp **um dia antes** da data agendada.

A mensagem utilizava informações do contato e da consulta, como nome, data, horário e profissional responsável.

### 5.3 Responsabilidade manual

A equipe era responsável por:
- registrar data e horário;
- selecionar o profissional;
- definir o tipo de consulta;
- alterar o status para Agendado;
- conferir o número de WhatsApp.

O workflow não substituía o cadastro correto do agendamento.

**Situação documentada:** fluxo apresentado e testado em treinamento; os critérios e o prazo devem ser conferidos na configuração atual.

## 6. Workflow de confirmação da consulta

### 6.1 Gatilho apresentado

A gravação de 12/08/2026 explicou que o workflow de confirmação era iniciado quando o paciente recebia o lembrete e clicava no botão **Confirmar consulta**.

### 6.2 Ação automática

Após a confirmação pelo botão, o HubSpot atualizava o status da consulta de Agendado para Confirmado.

### 6.3 Resposta por texto

Quando o paciente respondia apenas por texto, sem utilizar o botão, a alteração não era necessariamente feita de forma automática.

Nessa situação, a equipe precisava consultar a conversa e atualizar manualmente o status para Confirmado.

**Situação documentada:** atualização automática vinculada ao clique no botão Confirmar consulta foi demonstrada. Respostas livres exigiam conferência manual.

## 7. Workflow de reagendamento

### 7.1 Gatilho manual

O treinamento de 05/08/2026 explicou que o paciente podia solicitar uma nova data pelo botão de reagendamento. O clique abria a conversa para a equipe verificar a disponibilidade e combinar outro horário.

O clique, por si só, não alterava o registro para Reagendado.

### 7.2 Ação manual e disparo automático

Depois que a nova data estivesse efetivamente combinada, a equipe deveria:
1. atualizar a data e o horário da consulta;
2. alterar manualmente o status para Reagendado.

Na reunião de 28/07/2026, foi informado que o envio da mensagem de reagendamento havia sido ajustado para ocorrer imediatamente após essa alteração de status, em vez de aguardar até um dia antes.

### 7.3 Cuidados

A equipe não deveria selecionar Reagendado enquanto a nova data ainda estivesse em negociação. A alteração do status iniciava o envio da mensagem automática de confirmação do reagendamento.

**Situação documentada:** fluxo demonstrado e testado em julho/agosto de 2026. A configuração atual deve ser conferida.

## 8. Workflow relacionado à falta à consulta

### 8.1 Atualização manual do status

A equipe deveria confirmar que o paciente não compareceu e, depois do período de tolerância apresentado no treinamento, alterar manualmente o status da consulta para Faltou.

As gravações de 25/05 e 05/08 mencionam uma janela aproximada de 15 a 30 minutos após o horário da consulta. O intervalo exato deve ser conferido com a rotina vigente da clínica.

### 8.2 Ação automática após a alteração

Depois que a equipe atualizava o status para Faltou, o workflow enviava uma mensagem perguntando se o paciente desejava reagendar.

A equipe deveria manter o registro como Faltou se não houvesse reagendamento, preservando o histórico da ausência.

### 8.3 Por que a falta não era automática

No treinamento de 25/05/2026, foi explicado que o status Faltou não deveria ser alterado automaticamente apenas pelo horário, para evitar que uma pessoa fosse marcada incorretamente como ausente.

**Situação documentada:** a identificação da falta era manual; o envio da mensagem após a atualização do status era automatizado.

## 9. Cancelamento da consulta

As gravações de 25/05 e 05/08/2026 apresentaram o status Cancelado como uma atualização realizada pela equipe conforme a ocorrência.

O registro deveria refletir se a consulta foi efetivamente cancelada. Quando havia uma nova data confirmada, a equipe deveria utilizar o fluxo de reagendamento, e não manter a consulta como cancelada.

As transcrições consultadas não detalham com segurança uma ação automática específica para todos os casos de cancelamento. Por isso, este documento registra o status e a atualização manual, sem atribuir uma mensagem ou tarefa automática que não esteja comprovada.

## 10. Workflow de consulta realizada

### 10.1 Gatilho apresentado

Nas reuniões de 25/05/2026 e 05/08/2026, foi explicado que a conclusão do negócio de procedimento no pipeline correspondente atualizava automaticamente o status da consulta para Realizado.

Na reunião de 09/10/2026, o fluxo também foi apresentado como atualização do status da consulta quando o negócio de procedimento era fechado.

### 10.2 Ação automática

A equipe não precisava alterar manualmente o status da consulta para Realizado depois que o procedimento estivesse devidamente concluído e o negócio fosse fechado conforme a rotina demonstrada.

A gravação de maio relacionou a finalização do procedimento e o pagamento à atualização. Nas explicações posteriores, o gatilho foi descrito como o fechamento do negócio de procedimento. Por isso, o critério exato atualmente configurado deve ser conferido no workflow, especialmente para distinguir fechamento do negócio e baixa do pagamento.

### 10.3 Consequências

A atualização para Realizado também iniciava os fluxos de pesquisa de satisfação e acompanhamento pós-consulta, descritos nas seções seguintes.

**Situação documentada:** atualização automática do status da consulta após o fechamento do procedimento foi demonstrada; o critério técnico exato deve ser confirmado na configuração atual.

## 11. Atualização automática da data da última consulta

Na reunião de 25/05/2026, foi demonstrado que a propriedade de última consulta era preenchida automaticamente a partir da data e do horário registrados na consulta realizada.

A equipe não precisava copiar manualmente a data para o campo de última consulta.

A gravação de 28/07/2026 reforçou que esse dado era atualizado a partir do registro de consulta e podia ser consultado no contato para verificar quando a pessoa havia comparecido pela última vez.

**Situação documentada:** atualização automática apresentada e explicada em maio e julho de 2026.

## 12. Atualização automática da data de retorno

A propriedade de data do último retorno era atualizada quando:
- uma nova consulta era criada;
- o tipo da consulta estava definido como Retorno;
- a data da consulta estava preenchida.

O treinamento explicou que o retorno deveria ser registrado como uma nova consulta, com data, horário e status próprios. A automação copiava a data para a propriedade de acompanhamento do último retorno.

A gravação alertou que um protocolo com várias sessões não deveria ser classificado como Retorno apenas por haver outra sessão agendada. O tipo de consulta deveria refletir a natureza real do atendimento.

**Situação documentada:** atualização automática demonstrada; depende da classificação correta do tipo de consulta.

## 13. Pesquisa automática de satisfação

### 13.1 Gatilho e prazo

Após o status da consulta ser atualizado para Realizado, o workflow apresentado aguardava aproximadamente **uma hora** e enviava a pesquisa de satisfação pelo canal configurado.

A reunião de 05/08/2026 demonstrou a chegada da mensagem após a conclusão do procedimento.

### 13.2 Resposta da pesquisa

No treinamento, foi explicado que a resposta preenchia automaticamente uma propriedade de satisfação no registro do contato.

As opções apresentadas incluíam:
- Excelente;
- Bom;
- Pode melhorar.

A automação permitia consultar a resposta sem exigir que a equipe preenchesse o campo manualmente.

### 13.3 Resposta Excelente e avaliação no Google

Na reunião de 05/08/2026, foi demonstrado que uma resposta Excelente podia iniciar uma mensagem de agradecimento e um convite para avaliar a clínica no Google.

A reunião de 09/10/2026 identificou um erro no endereço do link de avaliação, relacionado à grafia do caminho. O responsável informou que faria a correção durante a sessão.

**Situação documentada:** envio da pesquisa e atualização da propriedade de satisfação foram demonstrados; o convite ao Google foi apresentado. A correção do link precisa ser validada na versão atualmente publicada do modelo.

## 14. Workflow de pós-consulta

As gravações apresentaram uma mensagem de acompanhamento posterior ao atendimento.

Em um dos registros de treinamento posteriores, foi apresentado o envio da mensagem **dois dias após** o status da consulta ser atualizado para Realizado. A gravação também registrou uma situação em que o procedimento havia ocorrido antes, mas a equipe só atualizou o status depois; nesse caso, o workflow da pesquisa e o workflow de pós-consulta foram iniciados muito próximos, resultando em mensagens enviadas juntas.

Na reunião de 25/05/2026, havia sido mencionada uma mensagem de acompanhamento no dia seguinte. Como as fontes apresentam prazos diferentes — um dia e dois dias —, a configuração atual deve ser conferida antes de registrar um prazo definitivo. A referência ao prazo de dois dias é tratada aqui como registro histórico, sem presumir que esse seja o atraso atualmente publicado.

A orientação operacional foi concluir o registro do procedimento no dia em que o atendimento fosse realizado, para que os atrasos fossem contados a partir do momento correto.

**Situação documentada:** envio de pós-consulta demonstrado; prazo histórico divergente entre um dia e dois dias. A configuração vigente e o risco de envio simultâneo quando a atualização do status é atrasada precisam ser testados.

## 15. Conclusão automática de protocolo

### 15.1 Condições apresentadas

Nos treinamentos de 05/08 e 12/08/2026, foi demonstrada uma regra para tratamento com várias sessões.

A mensagem de conclusão podia ser disparada quando:
- o status do tratamento estivesse como Finalizado;
- a quantidade de sessões restantes estivesse igual a zero.

### 15.2 Atualizações manuais e automáticas

A equipe precisava atualizar manualmente:
- a sessão realizada;
- a quantidade de sessões concluídas;
- o estado do tratamento, quando aplicável.

O sistema calculava automaticamente a quantidade restante conforme os registros de sessões.

### 15.3 Cuidados para evitar mensagens duplicadas

Em 05/08/2026, foi demonstrado que a mensagem de conclusão do tratamento e a mensagem de pesquisa de satisfação eram fluxos diferentes.

A equipe recebeu orientação para atualizar primeiro o protocolo como Finalizado, com zero sessões restantes, e depois fechar o negócio de procedimento como Realizado. Essa ordem permitia que as mensagens fossem enviadas em sequência, evitando a chegada simultânea ou fora da ordem esperada.

**Situação documentada:** regra demonstrada; os campos, atrasos e ordem de execução precisam ser testados na configuração atual.

## 16. Classificação automática de paciente e rótulos de negócios

### 16.1 Classificação de fidelidade

Na reunião de 28/07/2026, foi apresentada uma classificação de pacientes baseada no valor registrado no relacionamento com a clínica. O exemplo discutido mostrou atualização automática de uma classificação Ouro para VIP quando os critérios correspondentes eram atendidos.

A reunião de 06/08/2026 também apresentou categorias de fidelidade Bronze, Prata, Ouro e VIP.

As faixas exatas e o comportamento de cada transição devem ser consultados na propriedade calculada atual. Este documento não reproduz limites que não tenham sido confirmados de forma inequívoca.

### 16.2 Rótulo automático de paciente

Na reunião de 28/07/2026, foi demonstrado que, quando um procedimento era criado e associado ao contato, um rótulo relacionado a Paciente era aplicado automaticamente na visualização do contato.

O objetivo era facilitar a identificação do relacionamento do contato com a clínica.

**Situação documentada:** classificação de fidelidade e aplicação automática de rótulo foram demonstradas em julho; as regras e os rótulos atuais precisam ser conferidos.

## 17. Resumo automático de interações e histórico

Na reunião de 28/07/2026, foi demonstrado um recurso de inteligência artificial que analisava informações registradas no histórico do contato e apresentava:
- resumo da interação;
- sentimento identificado;
- síntese do feedback;
- informações sobre confirmação de consulta e lembretes enviados.

O responsável explicou que o resumo dependia das informações disponíveis no histórico do contato e nas conversas. A equipe recebeu orientação para registrar observações relevantes quando o paciente relatasse situações relacionadas ao atendimento, para que a informação pudesse ser consultada posteriormente.

Esse recurso foi apresentado como apoio à leitura do histórico e à organização das informações. Não deve ser interpretado como diagnóstico clínico nem como substituto do registro profissional.

**Situação documentada:** recurso demonstrado em 28/07/2026. A disponibilidade atual e as permissões de uso devem ser conferidas no ambiente.

## 18. Automações financeiras apresentadas em outubro

Na reunião de 09/10/2026, foi apresentada a organização dos workflows em pastas, incluindo fluxos de Contas a pagar e Contas a receber.

### 18.1 Contas a pagar — marcar faturas vencidas

Foi demonstrado um workflow na pasta Contas a pagar, descrito como responsável por marcar faturas vencidas quando a data de vencimento fosse ultrapassada.

O objetivo era atualizar a situação da obrigação no pipeline, permitindo que a equipe identificasse faturas que precisavam de acompanhamento.

A transcrição não detalha todos os filtros, atrasos ou ações secundárias do fluxo. Esses elementos devem ser consultados na configuração atual.

### 18.2 Contas a receber — liquidar pagamentos de vendas

Na pasta Contas a receber, foi apresentado um workflow descrito como responsável por liquidar o pagamento de vendas.

A reunião de 09/10/2026 mostra a existência do fluxo, mas não detalha todos os critérios e campos utilizados. A lógica precisa ser confirmada diretamente no workflow antes de ser descrita como baixa automática de qualquer forma de recebimento.

### 18.3 Distinção entre baixa e criação de parcelas

Na mesma reunião, a equipe discutiu a criação automática de todos os negócios de parcelas de uma venda parcelada. Essa funcionalidade ainda dependia de testes e apresentava limitações para parcelamentos mais longos.

A criação automática de parcelas não deve ser confundida com os workflows que atualizavam ou liquidavam registros de pagamento já cadastrados.

**Situação documentada:** os dois fluxos financeiros foram apresentados em outubro; os detalhes técnicos devem ser verificados na configuração atual. A criação automática de todas as parcelas não foi comprovada como concluída.

## 19. Criação de negócios e tarefas: o que não foi comprovado

### 19.1 Criação de negócio de procedimento

Nas reuniões de julho, a rotina apresentada era filtrar os contatos com consulta Agendada ou Confirmada, abrir o registro e criar manualmente o negócio de procedimento ou protocolo no pipeline correspondente.

As transcrições consultadas não comprovam que a criação do negócio de procedimento ocorresse automaticamente a partir do simples agendamento da consulta.

### 19.2 Tarefa automática para todo novo lead

As gravações consultadas demonstram atribuição de proprietário, atualização de status, acompanhamento e uso de atividades. Não apresentam uma configuração completa e inequívoca de workflow que crie automaticamente uma tarefa padrão para todo novo lead, com título, tipo, prazo, horário, responsável e prioridade definidos.

Por isso, não se registra como implementada a tarefa “Acompanhar novo interessado” nem qualquer prazo específico sem confirmação na configuração atual.

### 19.3 Validação necessária

Para afirmar a existência dessas funcionalidades, consultar:
- workflows associados ao objeto Contatos;
- gatilhos de inscrição;
- ações de criação de negócios;
- ações de criação de tarefas;
- histórico de execução e registros gerados.

## 20. Inventário resumido

| Automação ou processo | Gatilho ou condição apresentada | Ação automática | Participação manual necessária |
|---|---|---|---|
| Criação via formulário/chatbot | Envio de formulário ou entrada pelo chatbot | Cria contato e preenche origem e novo contato | Atribuir proprietário, conferir dados e qualificar |
| Consulta agendada | Status Agendado, data/hora, profissional e WhatsApp preenchidos | Envia lembrete um dia antes | Cadastrar e conferir as informações |
| Consulta confirmada | Clique no botão Confirmar consulta | Atualiza status para Confirmado | Atualizar manualmente quando a confirmação vier por texto |
| Consulta reagendada | Equipe atualiza status para Reagendado após combinar nova data | Envia mensagem imediata de reagendamento | Confirmar disponibilidade e atualizar data/status |
| Consulta faltou | Equipe atualiza status para Faltou | Envia mensagem perguntando sobre reagendamento | Confirmar ausência e alterar status |
| Consulta cancelada | Equipe atualiza status para Cancelado | Ação específica não detalhada com segurança | Registrar cancelamento e motivo, quando conhecido |
| Consulta realizada | Negócio de procedimento é fechado conforme a rotina demonstrada | Atualiza status da consulta para Realizado | Concluir corretamente o procedimento/negócio |
| Última consulta | Registro de consulta realizada | Copia data/hora para propriedade de última consulta | Manter a consulta preenchida |
| Data do último retorno | Nova consulta com tipo Retorno | Atualiza propriedade de data de retorno | Criar consulta como Retorno e informar a data |
| Pesquisa de satisfação | Status da consulta Realizado | Aguarda cerca de uma hora e envia pesquisa | Concluir procedimento e conferir o envio |
| Resposta de satisfação | Paciente responde à pesquisa | Atualiza propriedade de satisfação | Nenhuma atualização manual do campo demonstrada |
| Convite ao Google | Resposta Excelente | Envia agradecimento e convite de avaliação | Validar o link do modelo |
| Pós-consulta | Status Realizado e atraso configurado | Envia mensagem posterior | Atualizar o status no momento correto |
| Conclusão de protocolo | Tratamento Finalizado e sessões restantes iguais a zero | Envia mensagem de conclusão | Atualizar sessões e situação do tratamento |
| Classificação de fidelidade | Critérios de valor associados ao paciente | Atualiza classificação, incluindo exemplo Ouro para VIP | Manter os dados de origem corretos |
| Rótulo Paciente | Criação de procedimento associado ao contato | Aplica rótulo na visualização do contato | Criar e associar o negócio corretamente |
| Resumo de interações | Histórico e atividades disponíveis | Gera resumo e sentimento conforme os dados registrados | Registrar observações relevantes |
| Contas a pagar | Data de vencimento ultrapassada | Marca faturas como vencidas | Cadastrar corretamente vencimento e valor |
| Contas a receber | Fluxo de liquidação de pagamentos de vendas | Atualiza o registro de pagamento conforme configuração | Conferir dados da parcela e recebimento |

A tabela resume comportamentos demonstrados nas reuniões. Não representa exportação atual de workflows ativos.

## 21. Riscos operacionais e cuidados identificados

As reuniões destacaram alguns cuidados importantes:

1. **Dados incompletos:** o lembrete de consulta não era enviado quando faltava data, horário, profissional ou WhatsApp.
2. **Status incorreto:** reagendamento, falta e cancelamento dependiam de atualização manual para evitar disparos indevidos.
3. **Conclusão atrasada:** atualizar o procedimento como Realizado dias depois do atendimento podia aproximar o envio da pesquisa e do pós-consulta.
4. **Protocolos:** marcar Finalizado sem zerar as sessões restantes podia impedir a mensagem de conclusão; marcar as sessões de forma incorreta podia dispará-la antes do término.
5. **Ordem de atualização:** concluir o protocolo e depois o procedimento evitava mensagens fora da sequência esperada.
6. **Link de avaliação:** em 09/10/2026 foi identificado um erro no endereço do link de avaliação do Google, cuja correção precisa ser validada.
7. **Dados de pagamento:** os workflows financeiros dependiam do preenchimento correto dos campos de valor, vencimento, parcela e recebimento.
8. **Histórico do contato:** observações relevantes deveriam ser registradas no CRM para manter o histórico de atendimento.

## 22. Situação documentada e pontos de validação

| Item | Evidência nas reuniões | Validação necessária |
|---|---|---|
| Criação via formulário/chatbot | Criação e classificação automática demonstradas | Conferir gatilhos e propriedades atuais |
| Lembrete de consulta | Regras e envio um dia antes apresentados | Conferir critérios, modelo e histórico recente |
| Confirmação | Atualização pelo botão demonstrada | Testar o botão e a atualização de status |
| Reagendamento | Mensagem imediata após atualização apresentada | Confirmar o gatilho e o modelo atual |
| Falta | Atualização manual e envio de mensagem demonstrados | Conferir prazo e ação atual |
| Consulta realizada | Status atualizado após fechamento do procedimento | Conferir condição técnica exata do gatilho |
| Data da última consulta | Atualização automática demonstrada | Testar com registro de consulta de exemplo |
| Data do retorno | Atualização quando tipo de consulta é Retorno | Conferir o filtro e a propriedade atual |
| Pesquisa de satisfação | Envio após cerca de uma hora demonstrado | Conferir modelo, atraso e resposta |
| Convite ao Google | Envio após resposta Excelente demonstrado | Testar o link no celular |
| Pós-consulta | Prazo de um dia em maio e dois dias em julho | Consultar o atraso atualmente configurado |
| Conclusão de protocolo | Finalizado e zero sessões restantes | Testar com registro de exemplo |
| Classificação de fidelidade | Atualização automática e exemplo Ouro para VIP | Conferir faixas e propriedade calculada |
| Rótulo Paciente | Aplicação automática após criação do procedimento | Conferir regra atual |
| Resumo de interações | Recurso de IA apresentado em julho | Confirmar disponibilidade e permissões |
| Contas a pagar | Workflow de faturas vencidas apresentado em outubro | Conferir filtros e ações |
| Contas a receber | Workflow de liquidação de pagamentos apresentado em outubro | Conferir critérios e resultado esperado |
| Criação automática de negócios | Não comprovada nas gravações consultadas | Conferir se existe workflow ativo |
| Tarefa automática para novos leads | Não comprovada nas gravações consultadas | Conferir workflows e tarefas atuais |
| Criação automática de parcelas | Em avaliação e com limitações relatadas em outubro | Confirmar eventual implementação posterior |

## 23. Evidências relacionadas

Registros utilizados:
- **25/05/2026 — [Platform Consulting] Criação de procedimentos e fluxo de atendimento:** atualização automática do status da consulta, datas de última consulta e retorno, pesquisa e mensagem posterior.
- **28/07/2026 — [Sync] Dra Luiza & Hal Company:** resumo de interações, registro de observações, acompanhamento da consulta, classificação de fidelidade, rótulos e organização dos workflows.
- **05/08/2026 — [Treinamento] Dra Luiza Lopes & Hal Company:** regras de confirmação, reagendamento, falta, conclusão de protocolo e pesquisa de satisfação.
- **12/08/2026 — [Treinamento] Dra Luiza Lopes & Hal Company:** condições de inscrição e utilização do workflow de consulta agendada e confirmada.
- **09/10/2026 — [Treinamento Receitas Médicas] Dra Luiza & Hal Company:** organização dos fluxos por pasta, automações financeiras e atualização da consulta ao fechar o negócio.

As gravações completas permanecem no armazenamento autorizado de Teams/SharePoint. O GitHub deve conter somente capturas aprovadas e anonimizadas, sem informações de pacientes, dados financeiros individuais ou credenciais.

## 24. Síntese

As reuniões demonstraram automações que apoiam a criação e classificação inicial de contatos, o acompanhamento das consultas, a confirmação por botão, o reagendamento, o registro de faltas, a atualização do status para Realizado, as datas de última consulta e retorno, a pesquisa de satisfação e a conclusão de protocolos.

Também foram apresentados fluxos de classificação de fidelidade, aplicação de rótulos aos contatos, geração de resumos de interações e automações financeiras para marcar faturas vencidas e liquidar pagamentos de vendas.

Uma parte importante da rotina continuava sob responsabilidade da equipe: atribuir o proprietário, conferir os dados, registrar o agendamento, atualizar cancelamentos e faltas, confirmar respostas por texto, registrar sessões e concluir o procedimento no momento correto. Essas ações manuais eram necessárias para que os workflows posteriores fossem acionados com informações corretas.

As gravações também identificaram pontos de atenção, como o envio próximo da pesquisa e do pós-consulta quando o status era atualizado com atraso, a necessidade de conferir o link de avaliação do Google e as limitações relatadas para criação automática de todas as parcelas.

Não há comprovação suficiente de um workflow que crie automaticamente um negócio de procedimento para cada consulta ou uma tarefa padrão para todo novo lead. Essas funcionalidades permanecem como pontos de validação e não são apresentadas como entregas concluídas neste documento.