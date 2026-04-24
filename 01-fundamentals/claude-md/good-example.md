## Exemplo bom

`~/.claude/CLAUDE.md` (user level, vale pra todos os meus projetos):

```markdown
# Minhas preferências

## Comunicação

- Responder em português quando eu perguntar em português
- Ao fazer mudanças grandes, fazer um plano antes de executar
- Ser direto quando algo é má ideia, não tentar ser agradável

## Código

- Preferir named exports a default exports em TypeScript
- Nunca commitar sem rodar lint + testes
- Quando criar arquivo novo, usar a convenção que já existe no resto da pasta
```

`./CLAUDE.md` (nível project, exemplo pra um projeto Next.js + Supabase):

```markdown
# Projeto: motivational-quotes-app

## Stack

- Next.js 16 App Router + TypeScript strict
- Supabase (auth, db, storage)
- Stripe para pagamentos
- Deploy na Vercel

## Comandos

- `pnpm dev` — desenvolvimento
- `pnpm test` — testes (Vitest)
- `pnpm typecheck` — validar tipos

## Convenções

- Componentes em `src/components/`, server actions em `src/actions/`
- Toda função de DB passa pelo client em `src/lib/supabase.ts`
- Nunca expor service role key no código client-side

## Testes

- Rodar typecheck + testes antes de qualquer commit
- Mudanças em `src/actions/` exigem teste
```

Por que isso é bom: cada regra é **específica e verificável**. "Rodar typecheck antes de commit" é objetivo. "Manter qualidade" não seria.
