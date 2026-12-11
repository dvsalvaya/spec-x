# spec-x

Skill de planejamento para o Codex. Transforma um briefing de projeto novo ou um pedido de mudança em uma especificação com critérios de aceite, um plano técnico e tarefas verificáveis. Segue as convenções do projeto e mantém o roadmap de Specs atualizado.

## Instalação

Clone este repositório na pasta de skills pessoais. No PowerShell:

```powershell
git clone https://github.com/dvsalvaya/spec-x.git "$HOME/.agents/skills/spec-x"
```

No macOS ou Linux:

```sh
git clone https://github.com/dvsalvaya/spec-x.git ~/.agents/skills/spec-x
```

## Exemplo de uso

Abra o projeto que deseja planejar no Codex e peça:

> Use $spec-x para planejar a exportação dos relatórios em CSV. Preserve os filtros atuais e me consulte se houver uma decisão de produto em aberto.

Para começar do zero em um hackathon:

> Use $spec-x para planejar nosso MVP a partir do PRD. Já escolhemos PWA e Supabase. Recorte o fluxo que precisamos demonstrar, planeje como rodá-lo localmente e divida a implementação em tarefas com dificuldade e modelos sugeridos.

Para um sistema novo, a skill entrevista o usuário e aguarda as respostas. Com o escopo definido, escreve um roadmap geral e detalha cada entrega combinada. Exemplo de estrutura:

```text
specs/
  roadmap.md
  catalogo/
    spec.md
    plan.md
    task.md
  pedidos/
    spec.md
    plan.md
    task.md
```

Em projetos existentes, a skill consulta o código e a documentação, levanta as decisões necessárias e entrega `spec.md`, `plan.md` e `tasks.md`, ou os equivalentes adotados pelo projeto. A implementação aguarda autorização explícita.

Consulte o [fluxo completo](SKILL.md) e os [modelos de documentos](assets/).
