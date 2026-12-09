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

## Estrutura

```
skills/<nome>/
  SKILL.md          # frontmatter + categorias por prioridade + referência rápida
  rules/<id>.md     # uma regra por arquivo: motivo, errado, certo, exceções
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

## Instalação

```bash
# Claude Code (pessoal, todos os projetos)
cp -r skills/frontend-react skills/react-native skills/backend-node skills/backend-csharp skills/csharp-external-integrations ~/.claude/skills/

# ou por projeto
cp -r skills/frontend-react .claude/skills/
```
