# Inventário e controle de evidências

## 1. Situação do repositório

A inspeção da árvore do repositório em 8 de dezembro de 2026 identificou, dentro da pasta `evidencias/`, arquivos Markdown de orientação e o índice resumido de reuniões. **Não foram localizados arquivos de captura de tela, imagens, PDFs ou vídeos anexados diretamente nesta pasta.** Foi acrescentada uma referência externa ao vídeo de evidência do projeto, hospedado no OneDrive e acessível pelo link registrado na seção 1.1.

As gravações e transcrições completas das reuniões foram consultadas nos ambientes de trabalho autorizados Microsoft Teams e SharePoint. A existência dessas gravações não significa que estejam anexadas ou publicadas no GitHub.

Este inventário diferencia:
- **Registro documental existente:** reunião, transcrição ou descrição técnica que já aparece na documentação do repositório.
- **Evidência visual pendente:** captura autorizada que ainda precisa ser exportada, anonimizada e anexada.
- **Validação posterior necessária:** teste que precisa ser repetido na configuração ou versão pública atual.

## 1.1 Vídeo de evidência disponibilizado

[Assistir ao vídeo de evidência do projeto no OneDrive](https://1drv.ms/v/c/fb652a2cbdd8c22a/IQCO-pSkdXgRTIQLKwWA6RoyAXHAy2yUtyrKQdIexRN7lFI?e=uA3Cs8)

**Localização:** OneDrive (link externo).
**Situação no GitHub:** somente o endereço foi registrado; o arquivo de vídeo não foi copiado para o repositório.
**Acesso:** sujeito às permissões de compartilhamento configuradas no OneDrive.
**Cuidados:** confirmar que o link abre para o público autorizado à avaliação acadêmica e que o vídeo não expõe dados pessoais, clínicos, financeiros ou credenciais.

## 2. Matriz de evidências

| Frente | Registro documental disponível | Evidência visual a reunir | Limite que deve ser preservado |
|---|---|---|---|
| Site institucional | Revisões em 29/10, 05/11 e treinamento de edição em 06/11/2026; publicação confirmada posteriormente pelo responsável | Página inicial publicada, páginas internas, versão móvel, editor Content Starter, URL pública e data de publicação | A data exata e a URL pública ainda não foram registradas. A reunião de 06/11 ainda mencionava DNS e verificações finais. |
| Formulários e chatbot | Testes registrados em 16/06/2026; revisão do formulário em 29/10/2026 | Formulário de teste, submissão recebida, contato criado com dados fictícios, origem identificada, chatbot e histórico anonimizado | O teste de junho não comprova o funcionamento atual de todos os formulários do site publicado. Repetir o teste na versão pública. |
| Marketing e segmentação | Treinamentos em maio, junho e agosto; campanha “Condições especiais” em 23/09/2026 | Segmento com critérios visíveis, configuração de automação, modelo de e-mail, teste enviado e relatório final da campanha | A lista selecionada com 1.610 registros não equivale a 1.610 mensagens entregues. Não afirmar aberturas, cliques ou conversões sem o relatório. |
| Lead Scoring | Demonstração das pontuações “Valor do Paciente” e “Conversão” em 06/08/2026 | Tela dos critérios, faixas, propriedades e exemplo fictício de pontuação | Parte das faixas não foi identificada com segurança. Não atribuir impacto sobre receita ou conversão. |
| CRM e pipelines | Treinamentos e revisões de maio a outubro; quatro pipelines principais e dois de estoque apresentados em 09/10/2026 | Tela de contatos fictícios, propriedades, etapas dos pipelines e associações anonimizadas | Não publicar contatos reais. A demonstração dos pipelines não comprova uso contínuo de todos os registros. |
| Estoque | Configuração e revisão em julho/agosto; treinamento prático em 29/09/2026 | Cadastro de produto demonstrativo, campos de SKU/lote/validade, entrada, saída e saldo do exercício | O exemplo de 20 entradas e 10 saídas, saldo 10, é exercício de treinamento, não inventário físico completo. |
| Financeiro | Revisão de Contas a Pagar e Contas a Receber em 12/08 e apresentação de workflows em 09/10/2026 | Estrutura dos pipelines, campos obrigatórios, visualizações e histórico de execução com valores fictícios ou ocultos | Foram identificados campos incompletos e inconsistências de relatório. Não apresentar como conciliação financeira validada. |
| Relatórios e indicadores | Painéis demonstrados em reuniões; responsável informou existência de 13 painéis | Captura de cada painel com nome, filtros, período e relatórios, sem dados individuais | Os 13 painéis ainda precisam ser conferidos individualmente. Valores históricos devem conter data e contexto. |
| Treinamentos | Registros de reuniões e índice cronológico entre maio e novembro de 2026 | Capturas de telas utilizadas nos exercícios ou materiais de apoio autorizados | Não publicar gravações completas nem dados de participantes sem autorização. |
| Reuniões | `08-reunioes/registros-de-reunioes.md` contém o índice resumido | Não é necessário anexar cada gravação; anexar somente atas ou materiais autorizados quando pertinentes | O índice é um resumo documental, não substitui a gravação ou a transcrição original. |

## 3. Capturas prioritárias

A ordem recomendada para completar o repositório é:

1. **Publicação do site:** captura da página inicial no domínio público, páginas internas relevantes, exibição móvel, URL e data efetiva da publicação.
2. **Formulário e CRM:** execução de um envio com dados fictícios e demonstração da criação do contato, origem e interesse.
3. **Campanha de e-mail:** relatório final da campanha de 23/09/2026, caso ainda esteja disponível, com entregas, rejeições, aberturas e cliques.
4. **Pipelines e automações:** capturas das etapas e dos workflows com nome, gatilho, condições, ações e situação atual.
5. **Controle de estoque:** captura do exercício de entrada e saída de 29/09/2026, identificando-o como demonstração.
6. **Painéis:** inventário dos painéis existentes, com seus nomes e filtros; não presumir que a quantidade informada de 13 já esteja validada.

## 4. Padrão de identificação dos arquivos

Utilizar nomes curtos, consistentes e sem dados de pacientes. Sugestão:

`AAAA-MM-DD_area_assunto_01.png`

Exemplos:
- `2026-12-08_site_home_publicado_01.png`
- `2026-12-08_site_formulario_teste_01.png`
- `2026-12-08_crm_pipeline_procedimentos_01.png`
- `2026-12-08_estoque_movimentacao_treinamento_01.png`

A data do nome deve ser a data real da captura, não a data de uma reunião anterior.

## 5. Legenda obrigatória para cada evidência

Ao anexar uma captura, registrar no README da subpasta ou em arquivo de índice:
- **Identificação:** código ou nome do arquivo.
- **Data da captura:** dia em que a imagem foi efetivamente obtida.
- **Origem:** tela, módulo ou atividade demonstrada.
- **Descrição:** o que a imagem permite observar.
- **Relação com o trabalho:** documento acadêmico ou técnico relacionado.
- **Classificação:** demonstração, teste, validação, publicação ou pendência.
- **Limitações:** o que a captura não comprova.

## 6. Privacidade e segurança

Antes de publicar qualquer evidência:
- ocultar nomes, telefones, e-mails, fotografias e identificadores de pacientes;
- remover informações de saúde, prontuários, receitas e histórico de procedimentos;
- ocultar valores individualizados, parcelas, dados bancários e informações confidenciais de fornecedores;
- remover credenciais, tokens, códigos de autenticação, URLs administrativas e dados de sessão;
- utilizar contatos fictícios ou registros de teste sempre que possível;
- confirmar que a captura está autorizada para compartilhamento acadêmico.

Não publicar gravações completas, transcrições integrais ou links privados de Teams e SharePoint neste repositório público.

## 7. Modelo de registro

```text
Arquivo:
Data da captura:
Origem/tela:
Descrição:
Documento relacionado:
Classificação:
Limitações:
Verificação de anonimização:
```

## 8. Critério de conclusão

Uma pasta temática só deve ser marcada como contendo evidência visual quando o arquivo correspondente estiver efetivamente anexado ao GitHub e puder ser aberto pelo repositório. Um README, uma transcrição ou a descrição de uma reunião não substitui a captura visual.

A evidência deve apoiar uma afirmação específica e proporcional ao que a imagem mostra. Não utilizar uma captura isolada como prova de funcionamento contínuo, resultado comercial ou validação de todos os cenários.
