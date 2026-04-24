# Skills — procedimentos reutilizáveis e sob demanda

## O que é

Uma **skill** é uma pasta com um arquivo `SKILL.md` que ensina o Claude a executar um procedimento específico. Diferente do CLAUDE.md (que carrega sempre no startup como contexto), a skill só entra no contexto **quando é invocada** — manualmente via `/nome-da-skill` ou automaticamente pelo Claude quando a `description` bate com o pedido.

É a resposta pra pergunta: "como eu paro de colar o mesmo playbook no chat toda semana?". Se uma seção do seu CLAUDE.md virou um procedimento passo-a-passo em vez de um fato, ela deve ser uma skill.

**Estrutura mínima:**

```
minha-skill/
└── SKILL.md      ← frontmatter YAML + instruções em markdown
```

**Frontmatter essencial:**

```yaml
---
name: minha-skill
description: O que ela faz e QUANDO usar (trigger phrases). O Claude usa isso pra decidir invocar automaticamente.
---
```

Arquivos extras (templates, scripts, exemplos) ficam na mesma pasta e são carregados só quando o SKILL.md referencia eles. Isso é o pulo do gato: reference docs gigantes custam zero até serem usadas.

## Os 4 níveis que existem

| Nível      | Caminho                                     | Escopo                   | Vai pro git?        |
| ---------- | ------------------------------------------- | ------------------------ | ------------------- |
| Enterprise | Configurado via managed settings            | Toda a organização       | Gerenciado          |
| Personal   | `~/.claude/skills/<nome>/SKILL.md`          | Todos os meus projetos   | Não (é minha home)  |
| Project    | `.claude/skills/<nome>/SKILL.md`            | Este projeto             | Sim                 |
| Plugin     | `<plugin>/skills/<nome>/SKILL.md`           | Onde o plugin estiver on | Via plugin          |

**Regra de precedência crítica (diferente de CLAUDE.md!):** skills **não são aditivas**. Quando existe o mesmo nome em níveis diferentes, o de prioridade maior vence: **enterprise > personal > project**. Plugin skills usam namespace `plugin:skill`, então nunca colidem.

Em monorepos, skills em `.claude/skills/` dentro de subpastas são descobertas automaticamente quando o Claude trabalha em arquivos daquela pasta (igual lazy loading de CLAUDE.md de subdiretório).

## Quando usar (e quando NÃO usar)

**Use skill para:**

- Procedimentos passo-a-passo reutilizáveis (`/deploy`, `/commit`, `/review-pr`)
- Playbooks que você cola repetidamente no chat
- Conhecimento volumoso que só importa em contextos específicos (evita poluir o startup)
- Ações com efeitos colaterais que você quer disparar manualmente (com `disable-model-invocation: true`)
- Contexto que precisa de argumentos (`/fix-issue 123` vira `$ARGUMENTS` no prompt)
- Pré-aprovar ferramentas pra um fluxo específico (`allowed-tools: Bash(git *)`)

**NÃO use skill para:**

- Regras duráveis que valem o tempo todo → vai pro **CLAUDE.md**
- Coisas que precisam rodar automaticamente em resposta a eventos → vira **hook**
- Formatação de código → deixa pro linter/prettier
- Um atalho de 2 linhas que você usa uma vez por mês (custo de manutenção > benefício)

## Problemas que encontrei

- **Skills under-triggam por default — a doc oficial do `skill-creator` reconhece isso.** Se a skill "não ativa", o problema quase sempre é `description` genérica demais. Solução: deixar a description **"pushy"**, com gatilhos explícitos no estilo *"Use sempre que o usuário mencionar X, Y ou Z"* ou *"Use when the user asks how something works"*. Escrever `description` é metade do trabalho da skill.

- **Descrição tem cap de 1.536 caracteres incluindo campos auxiliares (`when_to_use`), truncamento silencioso.** Passou disso, some sem aviso e o Claude deixa de invocar. Front-load do gatilho mais importante. Não escrever romance no `description`.

- **Skills simples não triggeram mesmo com description perfeita.** Se a tarefa é trivial (ex: "leia esse PDF"), o Claude resolve direto com as tools dele e ignora a skill. Skills existem pra tarefas que se beneficiam de **procedimento estruturado**. Se a minha skill só faz algo que o Claude já fazia sozinho, ela não tem razão de existir.

- **Precedência é diferente de CLAUDE.md: enterprise > personal > project.** CLAUDE.md se soma entre níveis (e briga arbitrariamente em conflito). Skill com mesmo nome em personal e project: **personal vence, project é suprimida** — some, não se funde. Se quero skill específica do projeto, uso **nome diferente e descrição mais específica** em vez de tentar sobrescrever.

- **Bundled skills da Anthropic aparecem no mesmo menu `/`.** Criar uma skill chamada `commit` sobrescreve a bundled. Verificar os nomes ocupados antes de batizar (`/skills` lista o que tá disponível).

- **`disable-model-invocation: true` é o mecanismo de segurança principal, não `allowed-tools`.** Pra skill com efeito colateral (`/deploy`, `/commit`, `/send-slack`), proibir o Claude de invocar sozinho é mais importante que restringir tools. `allowed-tools` é camada adicional, não substituto — se o Claude puder invocar, ele vai invocar.

- **`allowed-tools` não funciona via Agent SDK — só via CLI.** Se a skill vai ser chamada por código (SDK/API), o frontmatter é ignorado e eu tenho que controlar tools pelo `allowedTools` da query. Pegadinha que morde na hora de ir pra produção.

- **`user-invocable: false` esconde do menu `/`, mas NÃO bloqueia o Claude de invocar via Skill tool.** Pra bloquear totalmente, regra de permissão `Skill(nome)` no `/permissions`.

- **SKILL.md não pode referenciar outras skills explicitamente.** Não existe "skill A chama skill B". Mas o Claude pode **usar várias skills juntas no mesmo turno** se múltiplas descriptions baterem. Composição é emergente, não declarada. Se preciso de fluxo determinístico entre skills, uso hook ou subagent, não skill.

- **SKILL.md acima de 500 linhas começa a ficar preguiçoso.** Padrão recomendado: quebrar em `references/ARQUIVO.md` e deixar o SKILL.md apontando pra eles (`see references/api-spec.md for details`). Mantém o contexto enxuto quando a skill ativa — só o SKILL.md entra, os references só se forem referenciados de fato.

- **Skill carrega uma vez e fica até o fim da sessão.** Se invoco e o conteúdo parece "sumir" depois de algumas respostas, o problema é priorização do modelo, não o arquivo. Reforça a `description` ou usa hook pra forçar.

- **Custom commands (`.claude/commands/*.md`) foram fundidos com skills.** `.claude/commands/deploy.md` e `.claude/skills/deploy/SKILL.md` criam o mesmo `/deploy`. Skills ganham o extra de pasta com arquivos de apoio. Colidiu no nome → skill vence.

- **Live change detection funciona dentro da sessão**, mas **criar uma pasta `.claude/skills/` nova exige reiniciar** pra começar a ser observada. Editar skills já existentes pega de imediato.

- **`!` para injeção de contexto roda ANTES do prompt chegar no Claude.** Um `` !`gh pr diff` `` no SKILL.md executa primeiro e o output substitui o placeholder. Útil pra injetar estado atual (git status, versão de dependência) sem gastar turn.

- **`context: fork` roda a skill num subagent isolado**, sem histórico da conversa. Bom pra tarefa pesada que ocuparia contexto à toa. Só faz sentido se a skill tiver uma **tarefa explícita** — skill de "referência/convenções" em fork recebe o guia e não tem o que fazer com ele.

## Experimento para fazer nesta pasta

1. Criar uma skill em `.claude/skills/haiku-summary/SKILL.md` que, ao ser invocada, faz o Claude resumir qualquer coisa em um haiku (5-7-5). Description específica com trigger phrases.
2. Abrir nova sessão do Claude Code na raiz do lab. Pedir um resumo de algo **sem** mencionar haiku — observar se a `description` fez ele invocar sozinho.
3. Invocar manualmente via `/haiku-summary` — comparar o output.
4. Criar uma segunda versão da **mesma skill** em `~/.claude/skills/haiku-summary/SKILL.md` com instruções ligeiramente diferentes (ex: 3-5-3 em vez de 5-7-5). Invocar de novo e observar qual venceu (personal deve ganhar de project).
5. Adicionar `disable-model-invocation: true` na versão do projeto e testar de novo: ela ainda aparece no `/` mas o Claude não invoca sozinho.
6. Registrar cada passo em `experiments/log.md` com setup e observação.

## Referência oficial

- [Extend Claude with skills](https://code.claude.com/docs/en/skills)
- [Agent Skills open standard](https://agentskills.io)
- [Frontmatter reference](https://code.claude.com/docs/en/skills#frontmatter-reference)
- [Permissions para skills](https://code.claude.com/docs/en/permissions)

## Próxima pasta

→ `01-fundamentals/slash-commands/` — como skills viraram a forma canônica de custom commands, e o que ainda faz sentido ter só em `.claude/commands/`.
