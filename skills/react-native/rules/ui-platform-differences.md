---
title: Diferença entre iOS e Android isolada e explícita
impact: MEDIUM
tags: platform
---

## Diferenças de plataforma

Comportamento que muda por plataforma usa `Platform.select` ou arquivos `.ios.tsx` / `.android.tsx`, num ponto só. `Platform.OS === ...` espalhado pelos componentes dificulta ler e testar.

**Errado:**

```tsx
<View style={{ elevation: Platform.OS === 'android' ? 4 : 0, shadowOpacity: Platform.OS === 'ios' ? 0.2 : 0 }} />
```

**Certo:**

```tsx
const shadow = Platform.select({
  ios: 'shadow-md',
  android: 'elevation-4',
  default: '',
})

<View className={shadow} />
```

Quando a diferença é grande (componente inteiro), crie `Component.ios.tsx` e `Component.android.tsx` com a mesma interface pública.
