---
title: Lógica e condições no controller hook; componente só renderiza
impact: HIGH
tags: architecture, hooks, separation-of-concerns, controller
---

## Controller hook

Cada página ou componente com lógica tem um par: `index.tsx` (ou `<Name>.tsx`) só com JSX, e `use<Name>Controller.ts` com state, queries, mutations, handlers e flags derivadas. O componente lê valores prontos com nomes simples e não monta condições.

**Errado:**

```tsx
export function FlowEditor() {
  const { nodes, edges, storedName } = useFlowStore()
  const { isSavingDraft, isPublishing, isDiscardingDraft, isReloadingFlow } = useFlowMutations()

  const isEditable = !isPublishing && !isDiscardingDraft && !isReloadingFlow
  const isBusy = isSavingDraft || isPublishing || isDiscardingDraft || isReloadingFlow
  const isFlowValid = useMemo(
    () => flowValidator(toFlowDefinition({ name: storedName, nodes, edges })).length === 0,
    [storedName, nodes, edges],
  )

  return <Canvas readOnly={!isEditable} />
}
```

**Certo:**

`useFlowEditorController.ts`

```ts
export function useFlowEditorController() {
  const { nodes, edges, storedName } = useFlowStore()
  const { status } = useFlowMutations()

  const flow = toFlowDefinition({ name: storedName, nodes, edges })
  const errors = flowValidator(flow)

  return {
    isBusy: status !== 'idle',
    isEditable: status === 'idle' || status === 'saving',
    isValid: errors.length === 0,
  }
}
```

`index.tsx`

```tsx
export function FlowEditor() {
  const { isBusy, isEditable, isValid } = useFlowEditorController()
  return <Canvas readOnly={!isEditable} />
}
```

Vários booleanos de "está fazendo X" viram um `status` único (`state-status-union`), e as flags saem de comparações simples com ele. Regra de domínio reutilizável (`flowValidator`) fica em `app/` ou `utils/`, com teste. O controller devolve só o que o JSX usa, e não um objeto com tudo.
