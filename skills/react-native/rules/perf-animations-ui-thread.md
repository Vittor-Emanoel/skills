---
title: Animações no thread de UI com Reanimated
impact: HIGH
tags: animation, reanimated
---

## Animações

Animação contínua (gesto, scroll, transição) roda no thread de UI com `react-native-reanimated`, guiada por `useSharedValue`. Atualizar `useState` a cada frame renderiza o componente 60 vezes por segundo e trava o JS.

**Errado:**

```tsx
const [offset, setOffset] = useState(0)
const onScroll = (e: NativeSyntheticEvent<NativeScrollEvent>) => setOffset(e.nativeEvent.contentOffset.y)
return <View style={{ opacity: 1 - offset / 200 }} />
```

**Certo:**

```tsx
const offset = useSharedValue(0)
const onScroll = useAnimatedScrollHandler((e) => {
  offset.value = e.contentOffset.y
})
const headerStyle = useAnimatedStyle(() => ({ opacity: 1 - offset.value / 200 }))

return <Animated.View style={headerStyle} />
```

Transições simples de montagem/desmontagem usam `entering`/`exiting` do Reanimated. Respeite "reduzir movimento" do sistema (`useReducedMotion`).
