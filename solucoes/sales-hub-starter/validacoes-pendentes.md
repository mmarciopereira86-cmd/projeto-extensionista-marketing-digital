# Validações técnicas do Sales Hub Starter

## 1. Objetivo e escopo

Este documento reúne as verificações necessárias para confirmar se as estruturas e automações do Sales Hub Starter descritas no projeto continuam configuradas e são utilizadas no ambiente atual da Clínica Dra. Luiza Lopes.

A revisão foi realizada em 08/12/2026 com base nos documentos e registros de reuniões já organizados no repositório. **Não representa uma auditoria ao vivo da conta HubSpot.** Portanto, os itens abaixo são pontos de conferência documental e operacional, não uma afirmação de que todos continuem pendentes ou estejam apresentando falhas.

Antes de marcar qualquer item como concluído, registrar a data da conferência, a tela ou o histórico de execução consultado e, quando aplicável, o responsável pela validação.

## 2. Prioridades de conferência

| Prioridade | Tema | Motivo |
|---|---|---|
| Alta | Formulários do site publicado | O teste de formulário registrado em junho de 2026 antecede a publicação do site institucional atual |
| Alta | Workflows de consultas e comunicação | As demonstrações são históricas; é necessário confirmar gatilhos, atrasos, mensagens e execuções atuais |
| Alta | Contas a receber e parcelamentos | Há divergência histórica de nomenclatura e a criação automática de todas as parcelas não foi comprovada |
| Alta | Resultado de procedimento versus pagamento | A equipe precisa registrar o resultado real sem confundir atendimento realizado com pagamento pendente |
| Média | Classificação do contato e ciclo de vida | É necessário alinhar o momento em que o lead passa a paciente e a definição de paciente ativo |
| Média | Pipeline de procedimentos e protocolos | É necessário confirmar etapas e a revisão de negócios antigos |
| Média | Contas a pagar e dados de fornecedores | Relatórios dependem de valores, vencimentos e associações corretas |
| Média | Permissões e responsabilidades | A matriz foi discutida, mas a aplicação final não foi comprovada |
| Média | Tarefas de acompanhamento | Não foi comprovada uma tarefa automática padrão para todo novo lead |

## 3. Formulários e captação no site institucional

**Referência pública:** [https://www.draluizalopes.com/](https://www.draluizalopes.com/)

O teste documentado em 16/06/2026 demonstrou que um formulário podia criar um contato no CRM e preencher a origem correspondente. Como esse teste ocorreu antes da publicação do site institucional atual, ele não comprova o funcionamento dos formulários que estão publicados hoje.

Verificar, com submissões de teste autorizadas:

1. Se cada formulário público está enviando os dados ao destino correto.
2. Se o HubSpot cria um contato ou associa a submissão a um registro já existente, evitando duplicidades indevidas.
3. Se a origem é preenchida corretamente, sem substituir uma origem conhecida por outra presumida.
4. Se tipo de contato, fase do ciclo de vida e status inicial são preenchidos conforme a configuração vigente.
5. Se o contato recebe proprietário ou se a atribuição continua dependendo de ação manual.
6. Se notificações, mensagens ou workflows são acionados conforme esperado.
7. Se a política de privacidade e os avisos apresentados ao titular correspondem ao tratamento realizado.

O chatbot demonstrado em reuniões anteriores não realizava o agendamento automático da consulta; a equipe precisava dar continuidade ao atendimento e combinar a data e o horário. Não afirmar que essa capacidade foi adicionada sem teste específico.

## 4. Contatos, propriedades e empresas

### 4.1 Tipo de contato, ciclo de vida e status do lead

As reuniões apresentaram essas três propriedades como dimensões diferentes:

- **Tipo de contato:** Lead, Paciente, Fornecedor, Parceiro, Funcionário ou Outro.
- **Fase do ciclo de vida:** Novo contato, Paciente ativo ou Paciente inativo.
- **Status do lead:** Novo, Tentativa de contato, Em atendimento, Agendado ou Perdido.

A documentação histórica relaciona o status Agendado à conversão do lead em paciente. Ao mesmo tempo, a definição de Paciente ativo também menciona pessoa que já realizou consulta ou passou a ser atendida. Confirmar com a clínica o critério operacional exato para a mudança de tipo e ciclo de vida, evitando atualizações em massa com base apenas na existência de um agendamento.

### 4.2 Proprietário e tarefas

Conferir a regra atual de atribuição do proprietário dos contatos criados por formulários, chatbot e cadastro manual. As gravações mostram que um contato criado automaticamente podia ficar sem proprietário e que a equipe deveria atribuir a pessoa responsável pelo atendimento.

Não foi comprovado um workflow que crie uma tarefa padrão para todo novo lead. Para confirmar essa funcionalidade, verificar workflows de contatos, gatilhos, ações de criação de tarefas, proprietário, prazo e histórico de execução. Até essa validação, documentar a criação de tarefas como manual ou não confirmada, conforme o caso observado.

### 4.3 Criação de empresas por domínio

Na reunião de 20/07/2026, a criação automática de empresas baseada no domínio do e-mail foi desativada na configuração apresentada para evitar registros empresariais desnecessários. O estado atual dessa opção deve ser conferido. Não confundir essa configuração com o recurso de enriquecimento de dados de uma empresa, que exige revisão humana.

## 5. Pipelines e registros de negócios

### 5.1 Procedimentos e protocolos

Conferir os pipelines e suas etapas atuais, mantendo a distinção entre:

- procedimento ou serviço que não é classificado como protocolo;
- protocolo ou tratamento organizado em várias sessões;
- situação do procedimento;
- situação do pagamento;
- status da consulta.

Um procedimento realizado com pagamento não recebido deve continuar registrado como realizado, com a situação financeira correspondente. Não utilizar Não realizado para representar apenas falta de pagamento.

A revisão de negócios antigos que estavam no pipeline Procedimentos foi discutida em julho de 2026. Confirmar se os registros que representavam protocolos foram revisados. Antes de movimentar negócios antigos ou realizar alterações em massa, examinar os workflows associados, pois a troca de pipeline pode alterar a etapa e potencialmente acionar automações.

### 5.2 Contas a pagar

Conferir etapas, campos e associações atuais, em especial:

- descrição da despesa;
- categoria;
- valor total no campo utilizado pelos relatórios;
- fornecedor associado como empresa;
- data de vencimento;
- data e situação do pagamento;
- forma e condição de pagamento;
- mês de referência.

O workflow para marcar faturas vencidas foi apresentado em 09/10/2026, mas a transcrição não detalha todos os filtros e ações. Conferir sua ativação e o histórico de execução. Não inferir integração bancária ou conciliação automática.

### 5.3 Contas a receber e parcelamentos

Os documentos técnicos registram **Pendente** como status inicial de uma parcela, enquanto a documentação financeira geral registra exemplos com status inicial **A Receber**. Conferir se essas expressões correspondem a uma etapa do pipeline, a uma propriedade separada ou a versões diferentes da configuração. Atualizar a documentação somente após identificar o campo e a nomenclatura vigentes.

Manter a distinção entre:

- pagamento efetuado pelo paciente;
- valor previsto para repasse à clínica;
- valor efetivamente recebido pela clínica.

O cadastro individual das parcelas foi demonstrado como rotina operacional. A baixa automática de parcelas de cartão já cadastradas foi demonstrada em um cenário específico. A criação automática de todas as parcelas a partir de um procedimento ou protocolo parcelado foi discutida, teve limitações relatadas e não foi comprovada como concluída. Não tratar esses fluxos como equivalentes.

## 6. Automações e workflows de atendimento

Para cada workflow, conferir nome, objeto, gatilho, filtros, ações, atraso, reinscrição, estado ativo/inativo e histórico de execução. Usar registros de teste e evitar mensagens não solicitadas a pacientes reais.

| Processo | Comportamento apresentado historicamente | Conferência necessária |
|---|---|---|
| Lembrete de consulta | Mensagem um dia antes, condicionada ao preenchimento de status, data, horário, profissional e WhatsApp | Testar inscrição, horário, modelo e entrega |
| Confirmação | Clique no botão Confirmar consulta atualizava o status; resposta por texto exigia conferência manual | Testar botão e atualização do registro |
| Reagendamento | Após a equipe combinar nova data e atualizar o status, era enviada mensagem imediata | Conferir gatilho e conteúdo |
| Falta | A equipe confirmava a ausência e atualizava manualmente o status após janela aproximada de 15 a 30 minutos | Confirmar tolerância atual e mensagem subsequente |
| Cancelamento | Atualização manual; ação automática específica não comprovada para todos os cenários | Conferir se há workflow associado |
| Consulta realizada | Fechamento do negócio de procedimento podia atualizar a consulta para Realizado | Conferir filtros e relação com o negócio correto |
| Última consulta e retorno | Atualização automática de propriedades foi demonstrada | Testar regras com consultas de exemplo |
| Pesquisa de satisfação | Envio aproximadamente uma hora após a consulta ser marcada como Realizado | Conferir atraso, canal, modelo e gravação da resposta |
| Avaliação no Google | Resposta Excelente podia disparar convite; foi relatado problema com link em dispositivos móveis em outubro | Testar link atual em celular antes de considerar corrigido |
| Pós-consulta | Fontes históricas mencionam um dia e dois dias | Confirmar atraso atualmente publicado e evitar mensagens próximas/duplicadas |
| Conclusão de protocolo | Tratamento Finalizado e sessões restantes iguais a zero podiam disparar mensagem | Testar condições e ordem de atualização |
| Classificação de fidelidade e rótulos | Mudanças automáticas foram demonstradas | Conferir faixas, propriedades e regras atuais |
| Resumo de interações | Recurso de IA foi apresentado | Confirmar disponibilidade, permissões e dados utilizados |

A divergência entre um e dois dias para a mensagem pós-consulta deve permanecer explícita até que a configuração atual seja consultada. Não escolher um prazo definitivo apenas com base em uma gravação histórica.

## 7. Automações financeiras

Verificar separadamente:

1. Workflow de Contas a Pagar para marcar faturas vencidas.
2. Workflow de Contas a Receber apresentado como liquidação de pagamentos de vendas.
3. Workflow de baixa automática de parcelas já cadastradas, demonstrado em cenário de cartão.
4. Solicitação de criação automática de todas as parcelas, cuja conclusão não foi comprovada.

Para cada fluxo, confirmar o registro de origem, as condições de inscrição, as propriedades alteradas e os registros efetivamente atualizados. Não afirmar que o workflow de liquidação cobre todos os métodos de pagamento sem teste.

## 8. Estoque, permissões e governança

Os pipelines de Entrada e Saída foram apresentados como estruturas adicionais aos quatro pipelines principais. Conferir etapas, campos e responsáveis atuais, mantendo a documentação de lote, validade e saldo no processo específico de estoque.

A reunião de 20/07/2026 discutiu permissões por objeto e riscos de exclusão ou mesclagem. Conferir os acessos atuais por função antes de afirmar que a matriz foi aplicada. O mesmo cuidado se aplica à identificação do responsável pelas movimentações de estoque.

## 9. Evidências que devem apoiar a validação

Quando autorizadas, registrar capturas sem dados reais identificáveis que demonstrem:

- formulário público de teste e contato de teste criado ou associado;
- propriedades e regras de classificação;
- pipeline e etapas atuais;
- campos financeiros e associações;
- gatilhos e ações dos workflows;
- histórico de execução com dados fictícios;
- permissões por perfil;
- teste de link de avaliação em dispositivo móvel.

As capturas devem ser datadas, legendadas e armazenadas na pasta de evidências correspondente. Não publicar nomes, telefones, e-mails, datas de consultas, dados clínicos, valores individualizados, dados bancários, documentos fiscais, conversas privadas ou credenciais.

## 10. Critério de encerramento

Uma validação só deve ser marcada como concluída quando houver:

- conferência da configuração vigente;
- teste controlado do comportamento esperado, quando aplicável;
- resultado registrado com data;
- evidência autorizada e anonimizada, quando necessária;
- atualização dos documentos técnicos e acadêmicos relacionados.

A existência de um workflow, pipeline ou propriedade não comprova por si só que o processo esteja ativo, correto, completo ou utilizado continuamente pela equipe.
