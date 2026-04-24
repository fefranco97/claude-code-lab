# Claude Code Lab

Meu laboratório pessoal pra aprender Claude Code de verdade — não só ler doc, mas quebrar, consertar e entender por que funciona.

## Por que este repo existe

Depois de meses usando Claude Code como chat-de-luxo e copiando skills dos outros, percebi que tava no platô: acumulando ferramentas sem internalizar os princípios. Este repo é a tentativa de sair daí executando cada conceito ao invés de só ler sobre ele.

A regra de ouro: **a cada hora escrevendo notas, pelo menos duas horas rodando código.** Se inverter, estou estudando teoria disfarçada.

## Estrutura

```
01-fundamentals/      # CLAUDE.md, Skills, Subagents, MCP — as 4 primitivas base
02-automation/        # Hooks, piping (claude -p), slash commands
03-orchestration/     # Git worktrees, multi-agent, context isolation
04-production/        # Agent SDK, agentes autônomos
experiments/          # Coisas que tentei, com log cronológico
```

Cada pasta tem um `README.md` seguindo o mesmo formato fixo (descrito abaixo). A pasta `experiments/` tem um `LOG.md` cronológico onde registro o que testei em cada sessão.

## Formato padrão dos READMEs de tópico

Cada README em subpasta segue esta estrutura, sem exceção:

1. **O que é** — em 2 frases, sem jargão
2. **Quando usar (e quando NÃO usar)** — decisão, não descrição
3. **Exemplo bom** — código que rodei e funcionou
4. **Exemplo ruim** — código que rodei e falhou, com a explicação do porquê
5. **Pegadinhas que me morderam** — lista curta, específica
6. **Referência oficial** — link pra doc

A seção de pegadinhas é a mais valiosa. É o que este repo tem que a doc oficial não tem.

## Convenções de commit

- `learn(topico): <o que aprendi>` — quando adiciono/edito README
- `exp(topico): <o que testei>` — quando commito um experimento
- `fix(topico): <o que estava errado>` — quando corrijo algo que tinha escrito errado antes

Para experimentos, sempre faço **dois commits**: um com a versão ruim/ingênua que falhou, outro com a versão corrigida. O diff entre os dois é a lição real.

## Como estudo aqui

1. Escolho um tópico da pasta atual do roadmap
2. Leio a doc oficial **uma vez**
3. Abro o README local e tento explicar com minhas palavras antes de voltar na doc
4. Escrevo um exemplo ruim (do que eu acho que funcionaria)
5. Rodo. Vejo quebrar (ou funcionar por acidente)
6. Corrijo até entender por que funciona/falha
7. Atualizo o README com as duas versões + pegadinhas
8. Adiciono linha no `experiments/LOG.md`

## Roadmap

| Bloco              | Semanas | Foco                                              |
| ------------------ | ------- | ------------------------------------------------- |
| 01 — Fundamentals  | 1–2     | Modelo mental: as 4 primitivas e como se encaixam |
| 02 — Automation    | 3–4     | Hooks + `claude -p` + chaining no shell           |
| 03 — Orchestration | 5–6     | Worktrees, subagents em paralelo, Superpowers     |
| 04 — Production    | 7–8     | Agent SDK, agentes rodando 24/7                   |

## Status

- [ ] 01-fundamentals/claude-md
- [ ] 01-fundamentals/skills-basics
- [ ] 01-fundamentals/subagents
- [ ] 01-fundamentals/mcp-servers
- [ ] 02-automation/hooks
- [ ] 02-automation/piping
- [ ] 02-automation/slash-commands
- [ ] 03-orchestration/worktrees
- [ ] 03-orchestration/multi-agent
- [ ] 04-production/agent-sdk
- [ ] 04-production/autonomous-agents

Marco como feito só quando tenho exemplo funcionando + README com as 6 seções preenchidas.
