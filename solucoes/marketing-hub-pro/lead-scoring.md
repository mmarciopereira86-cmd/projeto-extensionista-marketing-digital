# Pontuação de Leads (Lead Scoring)

## 1. Objetivo

Este documento registra a funcionalidade de pontuação de contatos apresentada no ambiente HubSpot da Clínica Dra. Luiza Lopes, durante o treinamento de 06/08/2026.

A reunião apresentou duas pontuações:
- **Valor do Paciente**;
- **Conversão**.

O propósito explicado foi utilizar propriedades e atividades registradas no CRM para atribuir pontos automaticamente e apoiar a identificação de contatos com maior ou menor nível de relacionamento, interesse ou potencial de conversão.

A documentação descreve os critérios que foram verbalmente apresentados na gravação. Quando a transcrição não permite identificar com segurança uma faixa ou regra, essa limitação é indicada em vez de completar a configuração por suposição.

## 2. Registro de referência

**Registro:** [Treinamento] Dra Luiza Lopes & Hal Company 06_08  
**Data:** 06/08/2026  
**Duração:** 50min07s  
**Trecho principal sobre pontuação:** aproximadamente 14min52s a 18min12s.

Durante a reunião, o responsável pelo projeto abriu a área de pontuação do contato e apresentou os detalhes das duas regras, explicando exemplos de propriedades, atribuição de pontos, atualização automática e penalizações.

A demonstração foi apresentada como uma configuração existente no ambiente naquela data. A gravação, isoladamente, não comprova quem criou originalmente cada critério, a data de criação, nem se as regras permaneceram inalteradas depois da reunião.

## 3. Visão geral das pontuações

| Pontuação | Finalidade explicada | Informações consideradas |
|---|---|---|
| Valor do Paciente | Considerar o histórico de procedimentos concluídos e os valores registrados | Quantidade de procedimentos realizados e receita/valor associado |
| Conversão | Considerar o preenchimento de informações e sinais de interesse ou avanço no atendimento | Dados do contato, interesse, interação com o site e status da consulta |

O responsável explicou que as pontuações eram atualizadas automaticamente conforme a equipe alimentava as informações no CRM.

A finalidade indicada na reunião era apoiar a identificação de contatos mais “quentes” ou “frios” e ajudar a clínica a selecionar públicos para campanhas específicas.

## 4. Pontuação “Valor do Paciente”

### 4.1 Quantidade de procedimentos realizados

A primeira regra apresentada considerava quantos procedimentos o paciente havia concluído.

As faixas e os pontos verbalmente identificados na gravação foram:

| Quantidade de procedimentos realizados | Pontuação apresentada |
|---|---:|
| 1 procedimento concluído | 10 pontos |
| De 2 a 4 procedimentos concluídos | 20 pontos |
| 5 procedimentos | 30 pontos |

O responsável explicou que a pontuação acumulava conforme os dados dos procedimentos eram registrados. A gravação não detalha o comportamento para quantidades superiores a cinco, nem informa se as regras eram aplicadas por faixa, de forma cumulativa ou por pontuação máxima de cada condição.

### 4.2 Valor ou receita registrada

Também foi demonstrada uma regra baseada no valor associado aos procedimentos ou à receita do paciente.

As faixas que podem ser identificadas com clareza na transcrição são:

| Valor mencionado | Pontuação apresentada |
|---|---:|
| Abaixo de R$ 2.000 | 5 pontos |
| A partir de R$ 2.000 e abaixo de R$ 5.000 | 15 pontos |

Na sequência, a transcrição apresenta números de pontos e valores com reconhecimento de voz inconsistente. Por esse motivo, as faixas seguintes não são reproduzidas como regras confirmadas.

**Conferência necessária:** consultar a configuração atual da pontuação no HubSpot para confirmar todas as faixas de receita, os limites exatos e os respectivos pontos.

### 4.3 Atualização automática

Durante a demonstração, o responsável mostrou que a pontuação era atualizada conforme a equipe registrava os procedimentos e os valores no CRM.

A explicação foi que a equipe não precisaria alterar manualmente a pontuação. O cálculo dependia da atualização correta das propriedades e dos registros de origem.

Assim, a confiabilidade desse indicador depende da qualidade dos dados:
- procedimento corretamente cadastrado;
- status de conclusão atualizado;
- valor registrado corretamente;
- associação correta do procedimento ao contato.

Se essas informações estiverem incompletas ou incorretas, a pontuação poderá não refletir o histórico real do paciente.

## 5. Pontuação “Conversão”

### 5.1 Critérios demonstrados

A segunda pontuação foi apresentada como uma forma de avaliar o preenchimento de dados e os sinais de interesse ou avanço do contato.

Entre os critérios mencionados estavam:
- nome preenchido;
- sobrenome preenchido;
- e-mail preenchido;
- telefone preenchido;
- interesse demonstrado;
- interação ou clique no site;
- status da consulta definido como agendado.

A gravação mostra que cada propriedade ou condição podia contribuir para a pontuação quando estivesse preenchida ou atendida.

### 5.2 Penalizações

Também foram apresentados critérios que reduziam a pontuação:

| Ocorrência | Penalização apresentada |
|---|---:|
| Consulta cancelada | -5 pontos |
| Falta à consulta | -15 pontos |

O objetivo explicado foi considerar comportamentos que poderiam indicar menor avanço ou menor compromisso com a consulta.

A gravação não detalha se as penalizações poderiam ser aplicadas repetidamente em múltiplos eventos, nem apresenta todas as regras de recuperação ou compensação de pontos. Esses comportamentos devem ser conferidos na configuração atual.

### 5.3 Escala de classificação

Durante a reunião, foi apresentada uma escala de classificação identificada como ABC. Um exemplo de contato apareceu na faixa A3, descrita verbalmente como uma das posições superiores da escala.

A transcrição não apresenta os limites numéricos de cada faixa ou a regra completa que transforma a pontuação em classificação. Por isso, este documento não define intervalos para A, B ou C.

**Conferência necessária:** verificar no HubSpot os limites da escala, os nomes das faixas e a relação entre a pontuação numérica e a classificação ABC.

## 6. Diferença entre Lead Scoring e classificação de fidelidade

Na mesma reunião, antes da apresentação do Lead Scoring, foi demonstrada outra propriedade calculada para classificar pacientes em categorias como **Bronze, Prata, Ouro e VIP**, de acordo com os valores registrados em seu histórico.

O responsável explicou que essa classificação tinha a finalidade de identificar pacientes com maior relacionamento financeiro ou fidelidade, facilitando a seleção de públicos para promoções específicas.

A demonstração mencionou, verbalmente:
- Bronze para gastos de até R$ 2.500;
- Prata para valores acima de R$ 2.500;
- Ouro em torno de R$ 10.000;
- VIP para valores acima de R$ 10.000.

A transcrição não define com precisão todas as fronteiras entre as categorias Prata e Ouro. Os intervalos exatos devem ser conferidos na propriedade calculada do ambiente.

**Importante:** essa classificação Bronze/Prata/Ouro/VIP foi apresentada como uma classificação financeira ou de fidelidade do paciente, e o próprio responsável a distinguiu do Lead Scoring. Portanto, ela não deve ser confundida com as duas pontuações “Valor do Paciente” e “Conversão”.

## 7. Exibição das pontuações no registro do contato

O treinamento mostrou a área de acompanhamento/engajamento do paciente e a visualização dos detalhes das pontuações.

Foi demonstrado que, no registro do contato, a equipe poderia consultar:
- pontuação de Valor do Paciente;
- pontuação de Conversão;
- propriedades consideradas pelos critérios;
- condições atendidas ou não atendidas;
- classificações exibidas a partir das pontuações.

O responsável também apresentou informações de engajamento relacionadas ao contato, como visitas ao site, envio de formulário, origem do contato e atividade de e-mail marketing.

Essas informações foram contextualizadas na ficha do contato, mas a transcrição não confirma que cada atividade de engajamento tenha pontuação positiva em todas as condições. Os pontos atribuídos devem ser verificados nas regras efetivamente configuradas.

## 8. Utilização pretendida pela equipe

A finalidade de negócio explicada no treinamento foi apoiar a identificação de públicos para ações de relacionamento e marketing.

Exemplos de utilização discutidos:
- identificar pacientes com maior histórico de procedimentos;
- distinguir contatos com mais informações preenchidas;
- reconhecer contatos que demonstraram interesse;
- observar se houve agendamento;
- considerar cancelamentos e faltas;
- apoiar a seleção de públicos para campanhas específicas.

O responsável explicou que a pontuação poderia ajudar a identificar contatos mais aquecidos para ações de comunicação.

A existência da pontuação não comprova que campanhas tenham sido disparadas com base nela, nem que os contatos com maior pontuação tenham apresentado maior taxa de conversão.

## 9. Dependência da qualidade dos dados

As pontuações dependem das propriedades e dos registros alimentados no CRM. Para que os valores tenham utilidade, a equipe precisa manter atualizados:
- dados cadastrais;
- interesse do contato;
- status da consulta;
- procedimentos realizados;
- status de conclusão dos procedimentos;
- valores associados;
- cancelamentos;
- faltas.

O treinamento de 06/08/2026 também abordou a importância de manter registros de atendimento e interações atualizados. Informações incompletas podem afetar a interpretação do relacionamento e a pontuação calculada.

A pontuação não substitui a avaliação da equipe nem deve ser utilizada isoladamente para decisões clínicas ou para definir a necessidade de um procedimento.

## 10. Situação documentada e limitações

| Item | O que a gravação demonstra | Limite ou validação necessária |
|---|---|---|
| Duas pontuações | “Valor do Paciente” e “Conversão” foram abertas e explicadas | Confirmar nomes e configurações atuais |
| Pontos por procedimentos | 10 pontos para 1; 20 para 2 a 4; 30 para 5 procedimentos | Confirmar comportamento acima de 5 e regra de acumulação |
| Pontos por valor | Abaixo de R$ 2.000: 5 pontos; de R$ 2.000 a menos de R$ 5.000: 15 pontos | Conferir as faixas seguintes, pois a transcrição está ambígua |
| Conversão | Nome, sobrenome, e-mail, telefone, interesse, clique no site e consulta agendada foram mencionados | Conferir pontos atribuídos a cada propriedade |
| Penalizações | Cancelamento: -5; falta: -15 | Conferir regras para múltiplos eventos e atualizações |
| Escala ABC | Exemplo de classificação A3 foi apresentado | Identificar limites e faixas da escala |
| Atualização automática | Atualização conforme os registros do CRM foi explicada | Consultar histórico e testar as regras atuais |
| Bronze/Prata/Ouro/VIP | Classificação de fidelidade por valor foi apresentada separadamente | Conferir limites exatos e não confundir com Lead Scoring |
| Impacto nos resultados | Pontuação foi apresentada como apoio à seleção de públicos | Não há evidência de aumento de conversão ou resultado comercial atribuído ao score |

## 11. Roteiro de validação da configuração atual

Para completar o registro técnico, consultar os detalhes das duas pontuações no ambiente HubSpot e documentar:

1. nome exato de cada pontuação;
2. objeto ao qual a pontuação está vinculada;
3. propriedades utilizadas em cada critério;
4. condições e operadores;
5. pontos positivos de cada regra;
6. penalizações;
7. limites da escala ABC;
8. comportamento para alterações e eventos repetidos;
9. data da última alteração, se disponível;
10. resultado de testes com registros de exemplo.

Os testes devem utilizar contatos de teste ou dados anonimizados. Não publicar pontuações associadas a pacientes identificáveis ou informações financeiras individuais.

## 12. Privacidade e uso responsável

As pontuações podem refletir informações de comportamento, atendimento e valores associados a pacientes. Para evidências públicas:
- não publicar nomes ou contatos de pacientes;
- não reproduzir valores individuais de procedimentos;
- não divulgar histórico clínico;
- não utilizar capturas que permitam identificar pessoas;
- apresentar apenas regras e dados agregados necessários à documentação;
- manter o acesso às propriedades e relatórios restrito aos usuários autorizados.

A pontuação deve servir como apoio administrativo e de relacionamento. Não deve ser interpretada como diagnóstico, avaliação clínica ou substituto do julgamento profissional.

## 13. Evidências relacionadas

**Registro principal:** [Treinamento] Dra Luiza Lopes & Hal Company 06_08, de 06/08/2026.

O trecho de aproximadamente 14min52s a 18min12s apresenta as duas pontuações e seus critérios. A gravação também demonstra a área de acompanhamento do contato, propriedades calculadas e a classificação financeira Bronze/Prata/Ouro/VIP.

As capturas autorizadas deverão ser organizadas na pasta evidencias/02-marketing-hub-pro/lead-scoring/. Antes da publicação, remover nomes, dados financeiros individuais, informações clínicas e outros identificadores.

## 14. Síntese

No treinamento de 06/08/2026, foram apresentadas duas pontuações no ambiente HubSpot: “Valor do Paciente” e “Conversão”. A primeira considerava a quantidade de procedimentos realizados e os valores registrados; a segunda considerava o preenchimento de dados, o interesse demonstrado, a interação com o site e o status da consulta. Também foram explicadas penalizações para cancelamentos e faltas e a atualização automática conforme os registros do CRM.

A mesma reunião apresentou separadamente uma classificação de fidelidade Bronze, Prata, Ouro e VIP, baseada nos valores associados ao histórico do paciente. Essa classificação não deve ser confundida com as duas pontuações de Lead Scoring.

A gravação comprova que as regras foram demonstradas e apresentadas como configuradas naquela data. Entretanto, algumas faixas de pontuação por receita e os limites da escala ABC não podem ser recuperados com segurança pela transcrição. A configuração atual deve ser conferida diretamente no HubSpot antes de publicar um inventário definitivo ou atribuir resultados de conversão ao uso do score.