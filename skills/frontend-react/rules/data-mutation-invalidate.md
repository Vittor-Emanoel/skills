---
title: Mutation invalida ou atualiza o cache que afeta
impact: HIGH
tags: data-fetching, tanstack-query, mutations
---

## Mutation atualiza o cache

Depois de criar, editar ou remover, as queries que mostram aquele dado estão desatualizadas. Invalide pelas keys da factory, ou atualize o cache direto quando a resposta já traz o dado novo. Recarregar a página ou guardar uma cópia em state local são sintomas dessa regra faltando.

**Errado:**

```ts
const mutation = useMutation({ mutationFn: updateOrder })
// a lista continua mostrando o valor antigo
```

**Certo:**

```ts
export function useUpdateOrder() {
  const queryClient = useQueryClient()
  return useMutation({
    mutationFn: updateOrder,
    onSuccess: (order) => {
      queryClient.setQueryData(orderKeys.detail(order.id), order)
      return queryClient.invalidateQueries({ queryKey: orderKeys.lists() })
    },
  })
}
```

Atualização otimista só quando a latência incomoda o usuário, e sempre com rollback em `onError`.
