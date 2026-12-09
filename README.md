# skills

Skills pessoais para agentes (Claude Code, Cursor, Codex etc.). O objetivo é que o agente escreva código do jeito que eu escreveria e evite os erros que eu não aceito em review.

## Skills

| Skill | Escopo | Status |
|---|---|---|
| [`frontend-react`](skills/frontend-react/SKILL.md) | React + TypeScript + Tailwind (web) | v0.2 |
| [`csharp-external-integrations`](skills/csharp-external-integrations/SKILL.md) | Integrações externas em C#: HttpClient, retry, timeout, circuit breaker, rate limit, webhooks | v0.1 |
| [`react-native`](skills/react-native/SKILL.md) | React Native + Expo: listas, NativeWind, TanStack Query, SecureStore, navegação, compatibilidade, testes | v0.1 |
| [`backend-node`](skills/backend-node/SKILL.md) | Node.js + TypeScript: Fastify, zod, Drizzle, vertical slice, Redis, OpenSearch, Vitest | v0.1 |
| [`backend-csharp`](skills/backend-csharp/SKILL.md) | C# / .NET: Clean Architecture, MediatR, Result, Dapper, UoW, Repository, Strategy, Factory, Hangfire | v0.2 |

## Instalação

Skills e agentes ficam em `~/.claude/` (no Windows, `C:\Users\<usuario>\.claude\`). Copie de novo sempre que editar o repo.

PowerShell (Windows), a partir da raiz do repo:

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills", "$HOME\.claude\agents" | Out-Null
Copy-Item -Recurse -Force .\skills\* "$HOME\.claude\skills\"
Copy-Item -Force .\agents\*.md "$HOME\.claude\agents\"
```

Bash (macOS/Linux):

```bash
mkdir -p ~/.claude/skills ~/.claude/agents
cp -r skills/* ~/.claude/skills/
cp agents/*.md ~/.claude/agents/
```

Para valer só em um projeto, copie para `.claude/skills/` e `.claude/agents/` dentro dele. O Claude Code detecta mudanças nessas pastas sem reiniciar; se um agente novo não aparecer, abra uma sessão nova.

## Como usar

**Skills** carregam sozinhas: o agente lê a `description` de cada `SKILL.md` e abre o skill quando a tarefa combina (editar um `.cs`, criar uma tela React Native etc.). Para forçar, peça pelo nome ("use o skill backend-node") ou digite `/backend-node`. O `SKILL.md` é só o índice; o agente abre `rules/<id>.md` quando precisa do detalhe. Quando uma regra conflita com um padrão do projeto, o projeto vence.

Combinações: `react-native` junto com `frontend-react`; `backend-csharp` junto com `csharp-external-integrations` quando houver chamada a API de terceiros.

**Testes:** o agente cria os testes e informa o comando; quem roda é você.

## Agentes

Skills dizem *como escrever* o código. Agentes (subagentes) são ajudantes com instrução e ferramentas próprias que rodam numa conversa separada e devolvem só o resultado, sem encher o contexto da sessão principal. Cada um é um arquivo `.md` em `~/.claude/agents/` com frontmatter (`name`, `description`, `tools`, `model`) e o prompt no corpo. O Claude os aciona pela `description` ou quando você pede pelo nome.

| Agente | Faz | Ferramentas |
|---|---|---|
| [`code-reviewer`](agents/code-reviewer.md) | Revisa o `git diff` contra as regras dos skills e lista violações por impacto | só leitura |
| [`test-writer`](agents/test-writer.md) | Cria os testes do código novo, sem executá-los | leitura e escrita |
| [`migration-reviewer`](agents/migration-reviewer.md) | Revisa migrations: retrocompatibilidade, índices, risco em produção | só leitura |

Exemplos de uso na sessão:

```
use o code-reviewer nas mudanças da branch
peça ao test-writer para cobrir o CancelOrderCommandHandler
use o migration-reviewer antes de eu aplicar essa migration
```

Dá para pré-carregar skills inteiros num agente com `skills: [backend-csharp]` no frontmatter, mas isso injeta o `SKILL.md` toda vez que o agente roda; por isso os agentes daqui leem só o skill e as regras que o diff toca.

## Estrutura

```
skills/<nome>/
  SKILL.md          # frontmatter + categorias por prioridade + referência rápida
  rules/<id>.md     # uma regra por arquivo: motivo, errado, certo, exceções
agents/<nome>.md    # um subagente por arquivo
```

O formato segue o [vercel-react-best-practices](https://github.com/vercel-labs/agent-skills): o `SKILL.md` fica enxuto (só índice) e o agente abre `rules/<id>.md` quando precisa do detalhe.

## Adicionando uma regra

1. Escolha a categoria e use o prefixo dela no id (`clean-`, `state-`, `ts-` ...).
2. Crie `rules/<id>.md` a partir do template abaixo.
3. Adicione uma linha na referência rápida do `SKILL.md`, na categoria certa.

```md
---
title: <regra no imperativo, dizendo o que fazer>
impact: CRITICAL | HIGH | MEDIUM-HIGH | MEDIUM | LOW
tags: <tags>
---

## <título curto>

<1-3 frases: o que dá errado sem a regra e por quê.>

**Errado:**

```tsx
<o erro que o agente costuma cometer>
```

**Certo:**

```tsx
<o padrão esperado>
```

<exceções e casos-limite, se houver>
```

Escreva o título e a referência rápida no positivo (o que fazer). O exemplo "Errado" existe para o agente reconhecer o padrão ruim, não como instrução.

