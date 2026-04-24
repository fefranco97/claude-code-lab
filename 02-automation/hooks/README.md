# Hooks — automação reativa a eventos do Claude Code

## O que é

Um **hook** é um comando (shell, HTTP, prompt ou subagent) que o Claude Code dispara automaticamente em pontos específicos do ciclo de vida da sessão — antes de usar uma tool, depois de submeter um prompt, ao iniciar a sessão, etc. Diferente de skills (que o Claude decide invocar) e CLAUDE.md (que é contexto passivo), hooks são **determinísticos**: se o evento acontece, o hook roda, não tem "o modelo decidiu que não precisa".

É a resposta pra pergunta: "como eu garanto que algo SEMPRE acontece, sem depender do bom humor do LLM?". Guardrails de segurança (bloquear `git push --force`), injeção de contexto (carregar env vars no SessionStart), auditoria (logar toda Bash call), gating de merge (rodar testes antes de commit) — tudo isso vira hook.

**Estrutura mínima (em `settings.json`):**

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": ".claude/hooks/block-rmrf.sh", "timeout": 10 }
        ]
      }
    ]
  }
}
```

O hook recebe JSON no stdin (`session_id`, `tool_name`, `tool_input`, `cwd`, etc.) e pode devolver JSON no stdout pra alterar o fluxo (`permissionDecision: "deny"`, injetar `additionalContext`, modificar `updatedInput`).

## Os eventos que existem

| Evento              | Quando dispara                                 | Uso típico                                      |
| ------------------- | ---------------------------------------------- | ----------------------------------------------- |
| `SessionStart`      | Início/resume de sessão, pós-compactação       | Carregar env vars, inicializar log              |
| `SessionEnd`        | Fim da sessão                                  | Cleanup, snapshot                               |
| `UserPromptSubmit`  | Usuário manda prompt                           | Injetar contexto, bloquear prompts sensíveis    |
| `PreToolUse`        | Antes de qualquer tool rodar                   | Guardrail: `allow`/`deny`/`ask`/`defer`         |
| `PostToolUse`       | Tool terminou com sucesso                      | Feedback, trigger downstream                    |
| `PermissionRequest` | Abriria um prompt de permissão                 | Auto-allow/deny sem interromper                 |
| `PreCompact` / `PostCompact` | Antes/depois de compactação de contexto | Preservar estado crítico                    |
| `Stop` / `SubagentStop` | Turn ou subagent terminou                 | Notificar, finalizar transação                  |
| `FileChanged`       | Arquivo foi modificado                         | Rodar linter, reindexar                         |

**Níveis de configuração (iguais aos de settings):**

| Nível   | Caminho                                 | Escopo                 | Vai pro git?                  |
| ------- | --------------------------------------- | ---------------------- | ----------------------------- |
| User    | `~/.claude/settings.json`               | Todos os meus projetos | Não                           |
| Project | `.claude/settings.json`                 | Este projeto, time     | Sim                           |
| Local   | `.claude/settings.local.json`           | Este projeto, só eu    | Não (colocar no `.gitignore`) |

Hooks de níveis diferentes **somam** (não sobrescrevem). Se user tem um hook `PreToolUse` pra `Bash` e o project tem outro, os dois rodam.

## Quando usar (e quando NÃO usar)

**Use hook para:**

- Guardrails de segurança que NÃO podem falhar (`git push --force`, `rm -rf`, escrita em paths sensíveis)
- Injeção automática de contexto no SessionStart (env vars, estado do repo, deploy atual)
- Auditoria/telemetria de tool usage pra análise posterior
- Gating de ações irreversíveis (rodar testes antes de `git commit`, lint antes de `Edit`)
- Auto-formatação pós-Edit (rodar prettier/eslint depois que o Claude modifica)
- Notificações (Slack/Discord quando um deploy é disparado)

**NÃO use hook para:**

- Procedimentos que o usuário invoca manualmente → vira **skill** ou **slash command**
- Regras declarativas ("sempre use TypeScript") → vai pro **CLAUDE.md**
- Lógica que depende de decisão do LLM ("às vezes faça X") → **não é hook**, é prompt
- Coisas caras em todo tool call (hooks rodam síncronos e bloqueiam — 200ms por Bash vira 30s numa sessão longa)

## Exemplo bom (ainda vou rodar)

Bloquear `rm -rf` em qualquer `Bash`, deixando passar o resto:

```bash
#!/bin/bash
# .claude/hooks/block-rmrf.sh
CMD=$(jq -r '.tool_input.command')
if echo "$CMD" | grep -qE 'rm\s+-rf'; then
  jq -n '{
    hookSpecificOutput: {
      hookEventName: "PreToolUse",
      permissionDecision: "deny",
      permissionDecisionReason: "rm -rf bloqueado pelo guardrail local"
    }
  }'
fi
exit 0
```

Por que funciona:
- Matcher `"Bash"` filtra no harness antes de invocar o script (não paga custo em toda tool)
- Decisão `deny` com `permissionDecisionReason` devolve contexto pro Claude entender o bloqueio em vez de ficar tentando de novo
- Exit 0 + JSON no stdout é o canal "normal"; exit 2 seria blocking error com stderr indo pro Claude

## Exemplo ruim (antipadrão conhecido)

Tentar fazer o hook "formatar depois de editar" sem matcher:

```json
{
  "hooks": {
    "PostToolUse": [
      { "hooks": [{ "type": "command", "command": "npx prettier --write ." }] }
    ]
  }
}
```

Por que falha:
- Sem `matcher`, roda em TODA tool (Read, Grep, WebFetch…). Prettier rodando depois de um `Read` é caro e inútil
- `--write .` reformata o repo inteiro toda vez, não só o arquivo tocado
- Nenhum tratamento de erro — se o prettier falhar (arquivo com sintaxe quebrada), a sessão quebra sem feedback claro

Versão decente: matcher `"Edit|Write"`, ler o `file_path` do `tool_input` e formatar só aquele arquivo, com timeout curto e exit 0 mesmo se o prettier falhar (porque formatação não deve bloquear edição).

## Pegadinhas (vou atualizar conforme morrer nelas)

- **Exit 2 é blocking; exit 0 com JSON é o canal normal.** Inverti isso no primeiro hook que escrevi e o script "funcionava" mas o Claude ignorava a decisão. Pra bloquear, ou exit 2 + mensagem no stderr, ou exit 0 + `permissionDecision: "deny"` no stdout. Os dois são válidos, mas misturar (exit 2 com JSON no stdout) é comportamento indefinido.
- **Matcher é regex, não glob.** `"Bash"` casa só `Bash`. `"Edit|Write"` casa os dois. `"*"` é inválido — pra tudo, omite o matcher (ou usa `".*"` se quiser ser explícito).
- **Hooks somam entre níveis (ao contrário de skills).** Se user e project têm `PreToolUse` pra `Bash`, os dois rodam em ordem. Se um bloqueia, os próximos não rodam. Pra debugar ordem, `/hooks` lista todos na ordem de execução.
- **Timeout default é generoso (60s).** Em hook crítico de guardrail, baixar pra 5-10s — se o script travar, a sessão fica travada junto.
- **Hooks rodam síncronos e bloqueiam o turn.** Um hook lento em `PreToolUse` de `Bash` transforma toda sessão em melaço. Se a operação for pesada (análise estática, chamada a serviço externo), rodar em background e logar em vez de bloquear.
- **HTTP hook + segredo no header = cuidado.** Usar `allowedEnvVars` no settings pra referenciar `$MY_TOKEN` em vez de hardcodar. Hardcodado vai pro git quando alguém commita o `.claude/settings.json`.
- **`disableAllHooks: true` é a saída de emergência.** Se um hook estraga a sessão, abrir o settings e setar isso pra conseguir trabalhar. Não existe flag de CLI pra bypass (por design — senão o guardrail não vale nada).
- **Hook de `SessionStart` roda em resume também.** Se ele printar "bem vindo" toda vez, vai encher a sessão. Checar `hook_event_name` ou usar `matcher` específico (`startup` vs `resume` vs `compact`).
- **`UserPromptSubmit` não vê o que o modelo vai fazer — só o texto cru do usuário.** Pra inspecionar a *resposta* do Claude, usa `PostToolUse` ou `Stop`.
- **Scripts precisam de `chmod +x` e shebang.** Óbvio, mas esqueci na primeira vez e o erro ("permission denied") só aparece no stderr do hook, não na UI principal. Debug: `tail -f ~/.claude/logs/hooks.log` (se existir no build atual) ou rodar o script manualmente com JSON mockado no stdin.
- **JSON malformado no stdout é tratado como "hook não disse nada".** Se esqueci de fechar um `}`, o Claude ignora silenciosamente a decisão. Validar com `| jq .` antes de confiar.
- **Hooks não conseguem ver o transcript completo por default** — só `transcript_path` aponta pro arquivo. Pra hook que precisa de histórico, ler o `.jsonl` manualmente. Custo de I/O em todo turn é alto — cache ou limitar às últimas N linhas.
- **Permissões de `Skill(...)` e hooks são camadas diferentes.** Um hook pode aprovar/negar tools, mas não consegue bloquear uma Skill sendo invocada. Pra bloquear skill, é regra de permissão no `/permissions`, não hook.
- **Hooks em `settings.local.json` não são compartilhados.** Se o guardrail é "do time", tem que ir pro `.claude/settings.json` (commitado). Local é só pra preferência pessoal.

## Experimento para fazer nesta pasta

1. Criar `.claude/hooks/block-rmrf.sh` e registrar em `.claude/settings.json` como `PreToolUse` com matcher `"Bash"`.
2. Abrir sessão e pedir explicitamente: `rode "rm -rf /tmp/teste"`. Observar se o hook bloqueia e qual mensagem aparece.
3. Tentar rodar `rm file.txt` (sem `-rf`). Tem que passar.
4. Adicionar um `SessionStart` hook que printa `git status --short` como `additionalContext`. Reabrir sessão e confirmar que o Claude viu o status sem precisar rodar Bash.
5. Criar um `PostToolUse` hook com matcher `"Edit|Write"` que roda `wc -l` no arquivo tocado e loga em `experiments/hooks.log`. Editar um arquivo e conferir o log.
6. Testar precedência: criar hook com mesmo `matcher` em `~/.claude/settings.json` E em `.claude/settings.json`. Observar que os dois rodam (ao contrário de skills, que suprimem).
7. Quebrar de propósito: escrever JSON inválido no stdout do hook, confirmar que o Claude ignora silenciosamente e não aplica a decisão.
8. Registrar cada passo em `experiments/LOG.md` com setup, comando, e comportamento observado.

## Referência oficial

- [Hooks reference](https://code.claude.com/docs/en/hooks)
- [Hook events e payloads](https://code.claude.com/docs/en/hooks#hook-events)
- [Exit codes e controle de decisão](https://code.claude.com/docs/en/hooks#exit-codes)
- [Settings.json schema](https://code.claude.com/docs/en/settings)

## Próxima pasta

→ `02-automation/piping/` — como encadear `claude -p` com hooks pra montar pipelines não-interativos.
