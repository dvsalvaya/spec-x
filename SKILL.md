---
name: spec-x
description: Planeja um projeto do zero, MVP de hackathon, feature ou nova fase com Spec-Driven Development. Use para pedidos de spec-x, especificação ou planejamento técnico com entrevista, specs por entrega e roadmap de evolução. Audita o projeto, resolve decisões de produto e entrega documentação para revisão antes da implementação.
---

# spec-x

Entregue uma especificação que outra pessoa consiga implementar e verificar. Ajuste a profundidade ao impacto. Uma alteração de tela pode caber em poucos critérios. Uma mudança que afete dados existentes merece cenários de atualização, falha e recuperação.

## 1. Comece pelo pedido e pelo repositório

- Identifique os resultados pedidos, as restrições e as decisões já aprovadas. Procure como o projeto identifica e organiza Specs (por exemplo, número, chave de issue ou slug). Preserve o identificador solicitado e confira se já existe uma Spec correspondente antes de criar outra. Use numeração sequencial apenas em projetos que adotem essa convenção.
- Leia as instruções aplicáveis, os documentos de produto e arquitetura e uma especificação comparável, quando existir. Use o estado atual da árvore, incluindo trabalho em andamento relevante. Se código e documentação divergirem, cite a evidência e explique qual conclusão depende de confirmação.
- Siga a mudança pelos pontos de entrada, consumidores e testes relevantes ao projeto. Em um projeto novo, use o briefing como ponto de partida e identifique o que ainda será criado. Registre caminhos reais e identifique arquivos novos como propostas.
- Para decisões que dependam de versões, cotas, preços ou políticas externas, consulte a documentação oficial vigente. Registre link, data, limite aplicável e efeito sobre o requisito. Se a viabilidade continuar incerta, indique como verificá-la antes da implementação afetada.

### Quando o projeto começa do zero

Use este caminho quando o pedido for iniciar um produto e só houver briefing, PRD ou esqueleto técnico. Em uma base existente, use o fluxo de mudança acima. Reaproveite decisões já documentadas, inclusive stack, prazo e equipe.

1. Antes de criar pastas ou escrever documentos, entreviste quem pediu o sistema. Parta do que já foi informado e pergunte sobre usuários, fluxos essenciais, regras, restrições e como reconhecer sucesso. Se o briefing já cobrir tudo, apresente o recorte e pergunte se corresponde ao sistema pretendido. Aguarde a resposta. Considere também as rodadas já realizadas na conversa.
2. Ao encerrar a entrevista, divida todo o escopo combinado em entregas com resultados observáveis. Indique o que entra na primeira demonstração, quais entregas dependem de outras e o que fica fora do escopo. Detalhe cada entrega acordada nesta rodada de planejamento.
3. Crie `specs/` na raiz com um único `roadmap.md` e uma pasta `<slug>/` por entrega, cada uma contendo `spec.md`, `plan.md` e `task.md`. Ao retomar, atualize as pastas correspondentes e preserve tarefas marcadas, evidências e histórico.
4. Distribua a preparação do projeto e as decisões de arquitetura entre os planos das entregas que as exigem. Inclua os passos para rodar o primeiro fluxo em um checkout limpo. Em hackathon, registre prazo, integrações simuladas e roteiro de demonstração com dados, ações e resultado esperado.

## 2. Entreviste para decidir

Pergunte quando respostas plausíveis mudarem o comportamento visível, o alcance, a privacidade, o custo ou a integridade dos dados. Formule um cenário concreto, ofereça opções com suas consequências e recomende uma quando houver fundamento. Por exemplo, se dois registros competem pela mesma posição ativa, pergunte qual deve continuar ativo e o que a pessoa poderá fazer com o outro depois.

Agrupe decisões independentes em rodadas curtas. Aguarde a resposta antes de fechar escolhas dependentes e avance no restante do planejamento. Para uma mudança em projeto existente, siga diretamente se o briefing e a auditoria resolverem as dúvidas. Registre a resposta como decisão do proprietário e traduza sua consequência em aceite, tarefa e teste. Registre escolhas técnicas reversíveis com a evidência que as sustenta.

## 3. Respeite o portão solicitado

Para projetos novos, conclua a entrevista da seção 1 antes de gerar qualquer arquivo. Se o usuário pediu revisão explícita antes de escrever, resuma objetivo, escopo, decisões, impactos e aceite e aguarde aprovação. Se pediu os três documentos nesta etapa, produza as minutas diretamente e identifique as pendências. Preserve os portões do repositório: quando a decomposição ainda aguardar aprovação, apresente as tarefas solicitadas como proposta. Use o status previsto no projeto; registre aprovador e data somente quando houver aprovação explícita correspondente.

## 4. Escreva os três documentos de cada entrega

Adote o idioma, o diretório de documentação, os nomes de arquivos e os modelos do projeto. Os três documentos abaixo descrevem os papéis de especificação, plano e tarefas; adapte seus títulos e identificadores à convenção encontrada. Em projetos novos, aplique a estrutura da seção 1. Em projetos existentes, preserve a localização e a grafia já adotadas, inclusive `tasks.md` quando for o nome usado.

- [spec.md](assets/spec-template.md) descreve o problema, quem usa a funcionalidade, escopo, requisitos, regras e aceite observável. Para cada fluxo relevante, descreva a alternativa ou falha que muda o resultado para a pessoa.
- [plan.md](assets/plan-template.md) liga achados da auditoria à arquitetura proposta, componentes impactados, dependências e verificações. Para operações que cruzam fronteiras de persistência ou serviços, defina o que fica durável, como retomar após interrupção e em que momento é correto anunciar sucesso.
- [task.md](assets/tasks-template.md) organiza pequenas entregas por dependência. Cada tarefa indica requisito e aceite, componente, teste e condição de conclusão. Marque paralelismo quando pré-requisitos e arquivos compartilhados permitirem. Com TDD, planeje teste que falha pelo comportamento esperado (RED), alteração mínima (GREEN) e refatoração com a suíte verde; mantenha o teste junto da tarefa correspondente.

### Classifique cada tarefa

Inclua em toda tarefa executável uma dificuldade e os modelos sugeridos da faixa, inclusive com um template próprio do projeto. Use a incerteza técnica, o acoplamento e o risco de erro para classificar. Quantidade de linhas ou tempo estimado, isoladamente, dizem pouco sobre a dificuldade.

| Dificuldade | Quando usar | Modelos sugeridos |
|---|---|---|
| simples | Mudança local com padrão conhecido e verificação direta. | Haiku |
| média | Implementação delimitada com contrato conhecido e alguns casos de borda. | Terra, Sonnet |
| difícil | Exige conciliar regras ou componentes com falhas relevantes e verificar a consistência entre eles. | Sol, Opus |
| complexa | Decisões interdependentes ainda precisam ser resolvidas juntas para demonstrar o resultado. | Fable, Astra |

Antes de manter uma tarefa complexa, tente isolar a decisão incerta, definir o contrato e separar as entregas verificáveis. Substitua a tarefa original pelas menores, reclassifique cada uma e atualize IDs, dependências e cobertura de aceite. Por exemplo, “implementar pedidos” pode virar “validar os dados de entrada”, “registrar um pedido” e “exibir a confirmação após o registro”. Se a divisão perder uma propriedade que só pode ser validada em conjunto, explique qual é essa propriedade e por que uma tarefa de integração separada seria insuficiente. Reserve a faixa complexa para esse caso. Os nomes dos modelos servem para orientar quem distribuirá o trabalho.

## 5. Mantenha o roadmap de Specs

Em projeto novo, mantenha o índice em `specs/roadmap.md`. Em projeto existente, localize o roadmap pelas instruções do projeto, pelos links da documentação e pelo conteúdo. Reutilize o índice de Specs existente, inclusive quando tiver outro nome ou ficar na raiz. Se o roadmap também cobrir marcos gerais, preserve-os e mantenha uma seção de Specs no mesmo documento. Em projeto existente sem roadmap, crie `ROADMAP.md` na área de documentação adotada ou, se ela ainda não existir, ao lado da coleção de Specs. Use uma linha por Spec com link, conclusão, dependências diretas, data do planejamento e data de conclusão. Siga o idioma e o formato de datas do projeto.

Para acompanhar as entregas do sistema, inclua o estado (planejada, em andamento, bloqueada ou concluída) e o progresso em tarefas verificadas/total. Use os itens de implementação com ID do documento de tarefas na contagem. Ao registrar avanço, bloqueio ou reabertura, confira os itens e atualize a linha correspondente.

Ao entregar o primeiro planejamento, registre sua data local, os pré-requisitos identificados e “Não”. Ao revisar a Spec, atualize a mesma linha pelo identificador ou link e preserve a data original. Quando apenas uma entrega de outra Spec for necessária, identifique essa entrega. Para dados históricos, use “—” quando a data for desconhecida.

Inclua no fechamento do documento de tarefas a atualização do roadmap, mesmo quando o repositório fornecer seu próprio modelo de tarefas. Quem verificar o último aceite registra “Sim” e a data de conclusão da Spec na mesma entrega. Aprovar um plano ou integrar código com aceite pendente mantém “Não”. Se a Spec for formalmente reaberta, volte a “Não” e retire a data de conclusão até a nova verificação. Na revisão cruzada, confira linha única, link, dependências e coerência com o status e com as evidências.

## 6. Faça a revisão cruzada e encerre

Em projetos novos, confira se cada entrega combinada tem uma pasta com os três arquivos e uma linha com link relativo válido no roadmap. Verifique também dependências entre pastas e ordens de execução impossíveis. Percorra cada requisito até seu aceite e a tarefa que o testa. Confira no sentido inverso se alguma tarefa amplia o escopo. Verifique dependências, decisões tomadas durante a conversa, cenários de regressão e nomenclatura dos componentes nos três arquivos. Corrija as divergências antes da entrega.

Apresente os arquivos e as descobertas que mudaram o plano. Destaque riscos, escolhas assumidas e decisões ainda necessárias. Inclua contagens, frentes paralelas, custos ou dependências externas quando pedidos ou determinantes para a execução. Encerre após a revisão documental e aguarde autorização explícita para implementar.
