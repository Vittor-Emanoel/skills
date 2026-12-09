---
name: frontend-react
description: Regras de código para frontend React + TypeScript + Tailwind (web). Use ao escrever, revisar ou refatorar componentes, hooks, tipos, estilos Tailwind ou data fetching no frontend.
license: MIT
metadata:
  author: vittor-emanoel
  version: "0.1.0"
---

# Frontend React

Regras para código React + TypeScript + Tailwind, ordenadas por impacto. Cada regra existe porque o erro oposto aparece com frequência em código gerado por agente.

## Stack padrão

O `package.json` do projeto é a fonte da verdade: siga a lib que já está instalada. Quando o projeto ainda não escolheu, use:

- Server state: TanStack Query
- Validação e tipos de dados externos: zod
- Forms: react-hook-form + zod
- Classes: `cn()` com clsx + tailwind-merge; variantes com cva
- Ordem de classes: prettier-plugin-tailwindcss (não ordene à mão)

## Como aplicar

1. Antes de escrever, leia as regras CRITICAL e HIGH que tocam o que você vai mexer.
2. Ao revisar, passe por todas as categorias. A revisão termina quando cada arquivo alterado foi checado contra cada regra aplicável e cada violação foi corrigida ou listada com o motivo de ficar.
3. Quando uma regra conflitar com um padrão já consolidado no projeto, siga o projeto e aponte o conflito.

## Categorias por prioridade

| Prioridade | Categoria | Impacto | Prefixo |
|---|---|---|---|
| 1 | Estado e effects | CRITICAL | `state-` |
| 2 | TypeScript | CRITICAL | `ts-` |
| 3 | Data fetching | HIGH | `data-` |
| 4 | Componentes e arquitetura | HIGH | `arch-` |
| 5 | Tailwind | MEDIUM-HIGH | `tw-` |
| 6 | Performance de render | MEDIUM | `perf-` |
| 7 | Acessibilidade e forms | MEDIUM | `a11y-` |

## Referência rápida

### 1. Estado e effects (CRITICAL)

- `state-derive-dont-sync`: calcule valores derivados durante o render
- `state-events-in-handlers`: lógica de interação no handler; effect só sincroniza com sistema externo
- `state-single-source`: cada dado tem um único dono; não copie props para state
- `state-status-union`: estado de fluxo como union discriminada
- `state-stable-keys`: `key` vem do id do item
- `state-functional-update`: setState baseado no anterior usa a forma funcional
- `state-effect-cleanup`: todo effect assíncrono ou com listener tem cleanup

### 2. TypeScript (CRITICAL)

- `ts-unknown-over-any`: `unknown` + narrowing
- `ts-honest-types`: tipos provados, sem `as` nem `!` para calar o compilador
- `ts-validate-boundaries`: dado externo passa por schema zod; o tipo vem de `z.infer`
- `ts-literal-unions`: unions de literais e objetos `as const` no lugar de `enum`
- `ts-component-props`: `type Props`, função comum, `ComponentProps<'el'>` para wrappers
- `ts-exhaustive-switch`: switch em union termina com check de `never`

### 3. Data fetching (HIGH)

- `data-query-library`: server state na lib de query, sem `fetch` em `useEffect`
- `data-parallel`: requisições independentes em paralelo
- `data-query-keys`: query keys de uma factory por feature
- `data-all-states`: UI trata loading, erro e vazio
- `data-mutation-invalidate`: mutation invalida ou atualiza o cache que afeta

### 4. Componentes e arquitetura (HIGH)

- `arch-module-level-components`: componentes definidos no nível do módulo
- `arch-composition`: composição e variantes explícitas no lugar de pilhas de props booleanas
- `arch-logic-in-hooks`: lógica com estado sai do JSX para hooks nomeados
- `arch-direct-imports`: import direto do arquivo, sem barrel `index.ts`
- `arch-named-exports`: export nomeado
- `arch-feature-folders`: código agrupado por feature, colocado com quem usa

### 5. Tailwind (MEDIUM-HIGH)

- `tw-cn-merge`: classes condicionais e externas passam por `cn()`
- `tw-static-class-names`: nomes de classe completos e literais
- `tw-variants-cva`: variantes de componente com cva
- `tw-design-tokens`: valores do tema; valor arbitrário só sem token equivalente

### 6. Performance de render (MEDIUM)

- `perf-memo-on-evidence`: `useMemo`/`useCallback`/`memo` só com motivo concreto
- `perf-lazy-routes`: rotas e componentes pesados com `lazy`
- `perf-lazy-state-init`: valor inicial caro passa como função
- `perf-split-context`: context separado por frequência de mudança
- `perf-ternary-render`: render condicional com ternário ou booleano explícito

### 7. Acessibilidade e forms (MEDIUM)

- `a11y-semantic-elements`: `<button>`, `<a>`, `<label>` no lugar de `div` clicável
- `a11y-labeled-controls`: todo controle tem nome acessível
- `a11y-forms`: forms com react-hook-form + schema zod

## Detalhe das regras

Cada regra tem um arquivo em `rules/<id>.md` com o motivo, exemplo errado, exemplo certo e exceções. Leia o arquivo quando a referência rápida não resolver o caso, por exemplo `rules/state-derive-dont-sync.md`.
