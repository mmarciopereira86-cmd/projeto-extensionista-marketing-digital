# Processos operacionais

Esta pasta reúne os procedimentos operacionais documentados durante a implementação e os treinamentos realizados com a Clínica Dra. Luiza Lopes. Os arquivos descrevem as rotinas apresentadas no ambiente utilizado pela clínica e distinguem o que foi demonstrado do que ainda depende de conferência.

Os registros não substituem sistemas contábeis, prontuários, protocolos clínicos ou documentos oficiais da clínica.

## Como interpretar os registros

A documentação utiliza os seguintes critérios:

| Termo | Como deve ser interpretado |
|---|---|
| Apresentado ou demonstrado | A rotina ou funcionalidade foi mostrada em reunião ou treinamento |
| Testado | Houve exercício ou teste prático documentado, sem necessariamente representar uso contínuo |
| Ação manual | A equipe precisava criar, revisar ou atualizar o registro |
| Configuração a conferir | A reunião apresentou o comportamento, mas a configuração atual e seu histórico precisam ser verificados |
| Não comprovado | As fontes consultadas não permitem afirmar que a funcionalidade foi implantada ou validada |

A data de uma reunião não deve ser tratada automaticamente como a data de implantação de uma configuração. Da mesma forma, uma demonstração não comprova que o processo permaneça ativo ou seja utilizado continuamente.

## Documentos disponíveis

| Documento | Escopo | Limite ou validação importante |
|---|---|---|
| [Procedimentos e protocolos](procedimentos.md) | Registro de procedimentos pontuais e tratamentos organizados em sessões | Manter o resultado do procedimento separado da situação do pagamento; a criação automática de um negócio para cada consulta não foi comprovada |
| [Contas a pagar](contas-a-pagar.md) | Despesas, obrigações, fornecedores, valores, vencimentos e pagamentos | Conferir valor total, datas e associação do fornecedor; o workflow de vencimento foi apresentado, mas seu estado atual deve ser verificado |
| [Contas a receber](contas-a-receber.md) | Parcelas, previsões de repasse e valores efetivamente recebidos | Distinguir pagamento do paciente do repasse à clínica; a baixa automática de parcelas cadastradas não equivale à criação automática de todas as parcelas |
| [Controle de estoque](controle-de-estoque.md) | Cadastro de produtos, entradas, saídas, lotes, validade e saldo | O exercício de 20 entradas e 10 saídas foi uma atividade de treinamento, não inventário físico; alertas automáticos e acesso individual do responsável não foram comprovados |
| [Receitas médicas — registros e limites](receitas-medicas.md) | Organização e revisão de materiais mencionadas nas reuniões de outubro | Não há evidência suficiente de implantação de módulo clínico, treinamento de prescrição ou validação médica dos conteúdos |

## Síntese das rotinas documentadas

### Procedimentos e protocolos

Foram apresentados pipelines distintos para procedimentos pontuais e tratamentos com várias sessões. A equipe precisava acompanhar o resultado do atendimento, as sessões e a situação do protocolo. A situação clínica/operacional do procedimento deve permanecer separada da situação financeira. A rotina apresentada para criação de negócios após o agendamento envolvia ação manual da equipe.

### Contas a pagar

O processo organizava despesas e obrigações, com associação a fornecedores e preenchimento de categoria, valor total, vencimento e pagamento. A documentação registra a apresentação de um workflow para identificar faturas vencidas, mas não afirma conciliação bancária ou funcionamento atual sem conferência.

### Contas a receber

O processo acompanhava valores previstos para a clínica, inclusive repasses de cartão e parcelas. Cada parcela foi demonstrada como registro individual. Foi apresentada a baixa automática de parcelas já cadastradas em um cenário de cartão; a geração automática de todas as parcelas permaneceu sem comprovação de conclusão.

### Controle de estoque

Foram apresentados registros de entrada e saída, identificação de produtos, quantidades, lotes, validade, estoque mínimo e relatórios. O exercício de treinamento demonstrou uma entrada de 20 unidades e uma saída de 10, com saldo exibido de 10. Esse exemplo não deve ser interpretado como contagem ou conciliação física do estoque.

### Receitas médicas

As fontes consultadas registram uma reunião de organização e revisão de materiais. O título de um encontro de outubro menciona treinamento de receitas médicas, mas a transcrição analisada concentrou-se principalmente em processos de CRM, finanças e estoque. Não se deve inferir treinamento clínico ou validação de prescrição a partir apenas do título da reunião.

## Pontos que dependem de validação na clínica

Antes de descrever as rotinas como plenamente implantadas e utilizadas, devem ser conferidos:

1. Etapas, propriedades e permissões atuais dos pipelines.
2. Status dos workflows e respectivos históricos de execução.
3. Completude dos cadastros e consistência dos dados financeiros.
4. Registros de estoque em comparação com a contagem física, quando aplicável.
5. Responsáveis e frequência de uso efetivo de cada rotina.
6. Aprovação de qualquer material clínico pelos profissionais habilitados da clínica.

Essas validações não devem ser presumidas a partir da existência dos documentos ou das demonstrações registradas nas reuniões.

## Privacidade e segurança

Não publicar nesta pasta dados identificáveis de pacientes, prescrições reais, diagnósticos, doses, históricos clínicos, valores financeiros individualizados, dados bancários, documentos fiscais, credenciais ou informações confidenciais de fornecedores.

Capturas destinadas ao repositório devem utilizar dados fictícios ou estar integralmente anonimizadas e aprovadas para compartilhamento. As gravações completas e os materiais confidenciais permanecem nos ambientes autorizados da clínica.

## Documentação relacionada

- [CRM e processos comerciais](../documentacao/08-crm-e-processos-comerciais.md)
- [Automações e workflows](../documentacao/09-automacoes-e-workflows.md)
- [Controle de estoque](../documentacao/10-controle-de-estoque.md)
- [Controle financeiro](../documentacao/11-controle-financeiro.md)
- [Relatórios e indicadores](../documentacao/12-relatorios-e-indicadores.md)
- [Treinamentos e capacitação](../documentacao/13-treinamentos-e-capacitacao.md)
- [Índice das evidências](../evidencias/README.md)
