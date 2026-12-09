---
title: Navegação tipada, rotas e params declarados
impact: HIGH
tags: navigation
---

## Navegação tipada

Rotas e parâmetros são tipados (expo-router com `typedRoutes`, ou React Navigation com `ParamList`). String de rota solta e `params` sem tipo quebram em runtime. Parâmetro é validado ao entrar na tela.

**Errado:**

```tsx
router.push('/order/' + order.id + '?tab=' + tab)
const { id } = useLocalSearchParams()
const total = fetchOrder(id as string)
```

**Certo:**

```tsx
router.push({ pathname: '/orders/[id]', params: { id: order.id, tab } })

const { id } = useLocalSearchParams<{ id: string }>()
```

Passe o id pela rota e busque o dado na tela (`data-tanstack-query`), em vez de empurrar o objeto inteiro como parâmetro: o objeto fica velho e não sobrevive a deep link. Siga a estrutura de pastas e o router do projeto.
