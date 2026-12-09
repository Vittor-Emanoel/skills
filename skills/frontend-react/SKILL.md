---
name: frontend-react
description: Regras de código para frontend React + TypeScript + Tailwind (web). Use ao escrever, revisar, refatorar ou testar componentes, hooks, tipos, estilos Tailwind, data fetching ou traduções i18n no frontend.
license: MIT
metadata:
  author: vittor-emanoel
  version: "0.2.0"
---

# Frontend React

Regras para código React + TypeScript + Tailwind, ordenadas por impacto. Cada regra existe porque o erro oposto aparece com frequência em código gerado por agente.

## Stack padrão

O `package.json` e a árvore de `src/` do projeto são a fonte da verdade: siga as libs e a estrutura que já existem. Quando o projeto ainda não definiu, use:

- Server state: TanStack Query
- Validação e tipos de dados externos: zod
- Forms: react-hook-form + zod
- Componentes interativos: Radix ou Base UI (headless) + Tailwind
- Classes: `cn()` com clsx + tailwind-merge; variantes com cva
- Testes: Vitest + React Testing Library + user-event + MSW
- i18n: a lib já instalada (react-i18next por padrão)
- Ordem de classes: prettier-plugin-tailwindcss (não ordene à mão)

## Como aplicar

1. Antes de escrever, leia a árvore de `src/` e as regras CRITICAL e HIGH que tocam o que você vai mexer.
2. Todo componente, controller hook ou util novo sai acompanhado do teste unitário.
3. Ao revisar, passe por todas as categorias. A revisão termina quando cada arquivo alterado foi checado contra cada regra aplicável e cada violação foi corrigida ou listada com o motivo de ficar.
4. Quando uma regra conflitar com um padrão já consolidado no projeto, siga o projeto e aponte o conflito.
5. Crie os testes, mas deixe a execução para o usuário: informe quais testes foram criados e o comando para rodá-los.

## Categorias por prioridade

| Prioridade | Categoria | Impacto | Prefixo |
|---|---|---|---|
| 1 | Código limpo | CRITICAL | `clean-` |
| 2 | Estado, effects e refs | CRITICAL | `state-` |
| 3 | TypeScript | CRITICAL | `ts-` |
| 4 | Componentes e arquitetura | HIGH | `arch-` |
| 5 | Data fetching | HIGH | `data-` |
| 6 | Testes | HIGH | `test-` |
| 7 | Tailwind | MEDIUM-HIGH | `tw-` |
| 8 | i18n | MEDIUM | `i18n-` |
| 9 | Performance de render | MEDIUM | `perf-` |
| 10 | Acessibilidade e forms | MEDIUM | `a11y-` |

## Referência rápida

### 1. Código limpo (CRITICAL)

- `clean-simple-names`: nomes curtos e diretos, no vocabulário do domínio
- `clean-english-only`: identificadores, arquivos, erros, logs e testes em inglês
- `clean-no-comments`: código autoexplicativo, sem comentários
- `clean-inline-transforms`: `filter`/`map` e checagens simples inline; helper reutilizável vai para utils

### 2. Estado, effects e refs (CRITICAL)

- `state-derive-dont-sync`: calcule valores derivados durante o render
- `state-events-in-handlers`: lógica de interação no handler; effect só sincroniza com sistema externo
- `state-ref-usage`: `useRef` só para DOM e valores que não aparecem na tela
- `state-single-source`: cada dado tem um único dono; não copie props para state
- `state-status-union`: estado de fluxo como union discriminada
- `state-stable-keys`: `key` vem do id do item
- `state-functional-update`: setState baseado no anterior usa a forma funcional
- `state-effect-cleanup`: todo effect assíncrono ou com listener tem cleanup

### 3. TypeScript (CRITICAL)

- `ts-unknown-over-any`: `unknown` + narrowing
- `ts-honest-types`: tipos provados, sem `as` nem `!` para calar o compilador
- `ts-validate-boundaries`: dado externo passa por schema zod; o tipo vem de `z.infer`
- `ts-literal-unions`: unions de literais e objetos `as const` no lugar de `enum`
- `ts-component-props`: `type Props`, função comum, `ComponentProps<'el'>` para wrappers
- `ts-exhaustive-switch`: switch em union termina com check de `never`

### 4. Componentes e arquitetura (HIGH)

- `arch-project-structure`: siga a estrutura do projeto; em projeto novo, separe app (lógica) e view (UI)
- `arch-controller-hook`: lógica e condições no `use<Name>Controller`; o componente só renderiza
- `arch-composition`: componente novo começa pela composição; sem composição, poucas props
- `arch-headless-primitives`: dialog, select, menu etc. sobre Radix/Base UI
- `arch-module-level-components`: componentes definidos no nível do módulo
- `arch-direct-imports`: import direto do arquivo, sem barrel `export *`
- `arch-named-exports`: export nomeado

### 5. Data fetching (HIGH)

- `data-query-library`: server state na lib de query, sem `fetch` em `useEffect`
- `data-parallel`: requisições independentes em paralelo
- `data-query-keys`: query keys de uma factory
- `data-all-states`: UI trata loading, erro e vazio
- `data-mutation-invalidate`: mutation invalida ou atualiza o cache que afeta

### 6. Testes (HIGH)

- `test-behavior-rtl`: Vitest + RTL, interagindo como o usuário, API mockada com MSW
- `test-self-explanatory`: descrição do comportamento em inglês, sem comentários

### 7. Tailwind (MEDIUM-HIGH)

- `tw-cn-merge`: classes condicionais e externas passam por `cn()`
- `tw-static-class-names`: nomes de classe completos e literais
- `tw-variants-cva`: variantes de componente com cva
- `tw-design-tokens`: valores do tema; valor arbitrário só sem token equivalente

### 8. i18n (MEDIUM)

- `i18n-no-hardcoded-copy`: em app multi-idioma, todo texto visível passa por `t()`
- `i18n-append-keys`: chaves novas no final do arquivo, em todos os idiomas

### 9. Performance de render (MEDIUM)

- `perf-memo-on-evidence`: `useMemo`/`useCallback`/`memo` só com motivo concreto
- `perf-lazy-routes`: rotas e componentes pesados com `lazy`
- `perf-lazy-state-init`: valor inicial caro passa como função
- `perf-split-context`: context separado por frequência de mudança
- `perf-ternary-render`: render condicional com ternário ou booleano explícito

### 10. Acessibilidade e forms (MEDIUM)

- `a11y-semantic-elements`: `<button>`, `<a>`, `<label>` no lugar de `div` clicável
- `a11y-labeled-controls`: todo controle tem nome acessível
- `a11y-forms`: forms com react-hook-form + schema zod

## Detalhe das regras

Cada regra tem um arquivo em `rules/<id>.md` com o motivo, exemplo errado, exemplo certo e exceções. Leia o arquivo quando a referência rápida não resolver o caso, por exemplo `rules/arch-controller-hook.md`.
