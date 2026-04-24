# CLAUDE.md — Memória persistente do projeto

## O que é

Um arquivo markdown que o Claude Code lê **no início de toda sessão** como contexto permanente. É o jeito de dizer "essas regras valem sempre neste projeto/pra este usuário, não me faça repetir a cada conversa".

Não é configuração no sentido estrito — o Claude **lê** como contexto e decide quando aplicar. Instruções específicas e curtas são seguidas com mais fidelidade que instruções longas e genéricas.

## Os 4 níveis que existem

| Nível        | Caminho                                | Escopo                                     | Vai pro git?                  |
| ------------ | -------------------------------------- | ------------------------------------------ | ----------------------------- |
| User         | `~/.claude/CLAUDE.md`                  | Todos os meus projetos                     | Não (é minha home)            |
| Project      | `./CLAUDE.md` ou `./.claude/CLAUDE.md` | Este projeto, compartilhado com o time     | Sim                           |
| Subdiretório | `./frontend/CLAUDE.md`                 | Só quando o Claude lê arquivos dessa pasta | Sim                           |
| Local        | `./CLAUDE.local.md`                    | Este projeto, só pra mim                   | Não (colocar no `.gitignore`) |

**Regra de carregamento crítica:** o Claude caminha pra cima a partir do diretório atual e carrega todo CLAUDE.md que encontrar — ancestrais são carregados no startup. **Subdiretórios só carregam quando o Claude abre um arquivo daquela pasta** (lazy loading). Irmãos nunca carregam — trabalhando em `frontend/`, eu não recebo `backend/CLAUDE.md` no contexto.

## Quando usar (e quando NÃO usar)

**Use CLAUDE.md para:**

- Regras duráveis do projeto ("sempre usar TypeScript strict", "commits em inglês")
- Convenções do time ("PRs precisam de testes", "nunca commitar direto na main")
- Contexto arquitetural que não muda toda semana
- Comandos de build/test específicos do projeto
- Terminologia específica do domínio ("neste projeto, 'usuário' sempre significa paciente")

**NÃO use CLAUDE.md para:**

- Procedimentos passo-a-passo reutilizáveis → vira **Skill**
- Regras que só valem em um tipo de arquivo → vira **project rule** em `.claude/rules/`
- Coisas que você quer disparar manualmente → vira **slash command**
- Preferências pessoais que não são do time → vai pro `CLAUDE.local.md` ou `~/.claude/CLAUDE.md`
- Formatação de código → deixa pro linter/prettier

## Problemas que encontrei

- **User vence project em skills, mas CLAUDE.md é diferente: todos são aditivos.** Os dois carregam juntos e as regras se somam. Se tem conflito, o Claude escolhe arbitrariamente — então evita escrever regras que contradizem as do seu user-level.

- **CLAUDE.local.md precisa estar no `.gitignore`.** Senão, quando eu commitar, vai pro repo. É fácil esquecer disso no começo do projeto.

- **Arquivo acima de 200 linhas faz o Claude começar a ignorar regras.** Se tá crescendo, quebra em `.claude/rules/*.md` e deixa só um índice no CLAUDE.md.

- **Lazy loading de subdiretórios confunde no começo.** Se eu colocar regra em `src/frontend/CLAUDE.md`, ela só entra no contexto quando o Claude abrir um arquivo dentro de `src/frontend/`. Se a regra é genérica, tem que estar mais acima.

- **Irmãos não se veem.** Regra em `backend/CLAUDE.md` não existe pro Claude quando tô em `frontend/`. Isso é bom pra token budget, mas vira armadilha se eu assumir que ele "sabe" do outro lado.

- **`/init` cria um esqueleto automático.** Começar com `/init` no projeto novo e refinar é mais rápido que escrever do zero.

- **O comando `#` adiciona regras rapidinho.** Digitar `# sempre usar async/await ao invés de .then()` no meio do chat faz o Claude perguntar em qual memória salvar. Ótimo pra capturar aprendizado sem parar o fluxo.

- **Auto-memory (MEMORY.md) é diferente de CLAUDE.md.** O Claude mantém o auto-memory sozinho, baseado em correções que eu faço ao longo das sessões. Não editar manualmente a não ser pra corrigir algo errado que ele aprendeu. Requer Claude Code v2.1.59+.

## Experimento para fazer nesta pasta

1. Criar um `CLAUDE.md` de user com 3 regras específicas e verificáveis.
2. Criar um projeto fake (ex: `test-project/`) com um `CLAUDE.md` que conflite com uma regra do user.
3. Abrir Claude Code em `test-project/` e pedir algo que dispare o conflito. Observar o que ele faz.
4. Rodar `/memory` e ver o que está carregado.
5. Commitar antes (setup) e depois (observação) com os resultados no `experiments/LOG.md`.

## Referência oficial

- [How Claude remembers your project](https://code.claude.com/docs/en/memory)
- [Project rules (.claude/rules/)](https://code.claude.com/docs/en/memory#project-rules)

## Próxima pasta

→ `01-fundamentals/skills-basics/` — como CLAUDE.md e Skills se separam (regras vs procedimentos)
