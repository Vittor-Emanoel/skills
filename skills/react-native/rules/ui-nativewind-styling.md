---
title: Estilo com Tailwind (NativeWind), sem objetos de style inline
impact: HIGH
tags: styling, tailwind
---

## Estilo com NativeWind

Se o projeto usa NativeWind, o estilo vai em `className` com as mesmas convenções de Tailwind do web. Objeto `style={{ ... }}` inline cria objeto novo a cada render e foge do design system. `StyleSheet.create` só quando o valor é calculado em runtime (animação, medida) ou o projeto não usa NativeWind (siga o projeto).

**Errado:**

```tsx
<View style={{ flexDirection: 'row', padding: 16, backgroundColor: '#111' }}>
  <Text style={{ color: '#fff', fontSize: 14 }}>{title}</Text>
</View>
```

**Certo:**

```tsx
<View className="flex-row bg-neutral-900 p-4">
  <Text className="text-sm text-white">{title}</Text>
</View>
```

Cores, espaçamentos e tamanhos vêm dos tokens do `tailwind.config`, não de valores soltos. Regras gerais de Tailwind em `frontend-react` (prefixo `tw-`).
