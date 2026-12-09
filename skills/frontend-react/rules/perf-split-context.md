---
title: Context separado por frequência de mudança
impact: MEDIUM
tags: performance, context, state-management
---

## Context separado por frequência

Todo consumidor de um context re-renderiza quando o `value` muda. Um provider único com tudo (usuário, tema, carrinho, posição do mouse) faz a app inteira re-renderizar a cada mudança pequena. E um `value={{ ... }}` criado inline muda a cada render do provider.

**Errado:**

```tsx
<AppContext.Provider value={{ user, theme, cart, setCart, cursor }}>
```

**Certo:**

```tsx
<UserProvider>        {/* muda raramente */}
  <ThemeProvider>
    <CartProvider>    {/* muda em interações */}
```

```tsx
function CartProvider({ children }: PropsWithChildren) {
  const [items, setItems] = useState<CartItem[]>([])
  const value = useMemo(() => ({ items, setItems }), [items])
  return <CartContext value={value}>{children}</CartContext>
}
```

Context serve para dado de baixa frequência e injeção de dependência. State global que muda muito, com seletores, vai numa store (Zustand ou a que o projeto usa). Server state vai na lib de query, nunca em context.
