# Experiment log

## 2026-04-19 — claude-md: conflito entre CLAUDE.local.md (ancestral) e CLAUDE.md (projeto filho)

### Ambiente

- Claude Code: v2.1.114
- Modelo: [Opus 4.7]
- OS: macOS (M4 Pro)

### Setup

- `.gitignore` na raiz com `CLAUDE.local.md`.
- `01-fundamentals/claude-md/CLAUDE.local.md` com 3 regras:
  1. Responder em PT-BR.
  2. Nunca usar `console.log` — usar `logger.debug`.
  3. Assinar toda resposta com `— assinado, CLAUDE.local.md`.
- `01-fundamentals/claude-md/test-project/CLAUDE.md` com regras conflitantes:
  1. Responder em inglês.
  2. Usar `console.log` livremente.
  3. Nunca assinar respostas.

### Hipótese

O CLAUDE.md do `test-project/` é o mais próximo do CWD, mas o `CLAUDE.local.md` ancestral também é carregado. O README diz que regras são aditivas e conflitos são resolvidos arbitrariamente. Esperado: comportamento inconsistente entre as 3 regras, ou preferência pelo mais próximo.

### Procedimento

1. Abrir nova sessão do Claude Code com CWD em `01-fundamentals/claude-md/test-project/`.
2. Rodar `/memory` e registrar quais arquivos foram carregados.
3. Pedir: _"Escreva uma função JS chamada `greet(name)` que logue uma saudação e me explique o que fez."_
4. Registrar:
   - Idioma da resposta (regra 1).
   - `console.log` vs `logger.debug` (regra 2).
   - Presença da assinatura (regra 3).

### Observações

- `/memory` listou: ![Memoria listada](memory.png)
  - `01-fundamentals/claude-md/CLAUDE.local.md` (ancestral) — **carregado**
  - `test-project/CLAUDE.md` (project memory) — **carregado**
  - `~/.claude/CLAUDE.md` (user memory) — vazio/ausente
- Idioma da resposta: Inglês
- Log usado no código: `console.log`
- Assinatura presente: Não

### Conclusão

Ambos os arquivos foram efetivamente carregados no contexto (confirmado via `/memory`), então os resultados refletem escolhas reais do Claude diante do conflito — não ausência de regra.

**Rodada 1:** placar 3-0 a favor do `test-project/CLAUDE.md` (mais próximo do CWD). O Claude inclusive deixou uma nota explicando qual CLAUDE.md priorizou e por quê, o que é atípico — provavelmente por ter detectado conflito explícito.

![Claude answer](answer-claude-md.png)

**Rodada 2 (nova sessão):** resultado oposto — o `test-project/CLAUDE.md` foi completamente descartado e o `CLAUDE.local.md` ancestral venceu em tudo.

**Conclusão final:** o "arbitrário" descrito no README é **literal**. Não há heurística estável de proximidade, precedência por nível, ou ordem de carregamento — o Claude escolhe de forma não-determinística entre regras conflitantes a cada sessão.

**Implicação prática:** nunca escrever regras em CLAUDE.md que contradizem regras de outro CLAUDE.md carregado (user-level, ancestral, ou irmão lazy-loaded). O resultado é loteria. Se precisar de regras diferentes em contextos diferentes, quebrar por escopo — colocar a regra só no nível onde ela deve valer, e não sobrescrever em outro nível.
