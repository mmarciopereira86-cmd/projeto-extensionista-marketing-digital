# Processo de Procedimentos e Protocolos

## 1. Finalidade

As reuniões apresentaram dois pipelines distintos para organizar atendimentos da clínica:

- **Procedimentos:** registros de procedimentos pontuais ou que não fossem tratados como protocolos recorrentes.
- **Protocolos:** tratamentos organizados em várias sessões ou em uma sequência de atendimentos.

O objeto de negócio do CRM foi utilizado para registrar e acompanhar esses processos. Um negócio associado a procedimento ou protocolo não representa necessariamente uma oportunidade comercial tradicional.

## 2. Pipeline Procedimentos

O pipeline Procedimentos foi apresentado para registrar o atendimento e seu resultado.

Nas configurações discutidas em julho, foram apresentadas situações como:
- Novo;
- Procedimento realizado;
- Não realizado.

A orientação foi manter a situação do procedimento separada da situação do pagamento. Um procedimento pode ter sido executado mesmo que o pagamento ainda esteja pendente. Não se deve utilizar Não realizado para representar apenas uma pendência financeira.

## 3. Pipeline Protocolos

O pipeline Protocolos foi destinado a tratamentos com várias sessões ou uma sequência recorrente de atendimentos.

Os registros e propriedades discutidos incluíam:
- situação do tratamento;
- sessões realizadas;
- sessões restantes;
- associação ao contato;
- negócios e procedimentos relacionados.

A equipe foi orientada a diferenciar procedimentos pontuais de protocolos e a revisar negócios históricos que estivessem no pipeline incorreto. A movimentação de um negócio entre pipelines exigia conferência da etapa resultante.

## 4. Relação com consultas

A jornada apresentada incluía o cadastro do contato, agendamento, atualização do status, criação e acompanhamento do negócio correspondente e atualização do resultado do atendimento.

Nas reuniões de julho, a criação do negócio de procedimento ou protocolo foi apresentada como uma atividade manual após filtrar contatos com consulta Agendada ou Confirmada. As gravações consultadas não comprovam que cada consulta agendada criasse automaticamente um negócio.

## 5. Automações relacionadas

Foram apresentados comportamentos como:
- envio de lembrete de consulta um dia antes, quando os campos necessários estivessem preenchidos;
- atualização do status para Confirmado após o clique no botão;
- mensagem de reagendamento após a equipe atualizar o status;
- mensagem de reagendamento após a equipe registrar Faltou;
- atualização da consulta para Realizado após o fechamento do negócio de procedimento, conforme o fluxo demonstrado;
- atualização de datas de última consulta e retorno;
- conclusão de protocolo quando estivesse Finalizado e as sessões restantes fossem zero.

Parte do processo dependia da equipe: criar o agendamento, atribuir o responsável, registrar confirmação por outros canais, atualizar cancelamentos e faltas, concluir o procedimento e atualizar as sessões.

## 6. Pontos de validação

As gravações comprovam demonstrações e treinamentos em diferentes datas, mas a configuração atual de cada workflow e o histórico de execução devem ser conferidos. Também não foi comprovado um workflow que crie automaticamente um negócio para cada consulta ou uma tarefa padrão para todo novo lead.

## 7. Privacidade

Não publicar nomes, informações clínicas, procedimentos associados a pacientes identificáveis, observações de atendimento ou históricos individuais. Utilizar dados de teste ou capturas totalmente anonimizadas.

## 8. Documentação relacionada

- [CRM e processos comerciais](../documentacao/08-crm-e-processos-comerciais.md)
- [Automações e workflows](../documentacao/09-automacoes-e-workflows.md)
- [Treinamentos e capacitação](../documentacao/13-treinamentos-e-capacitacao.md)
