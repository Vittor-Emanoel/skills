---
title: Acessibilidade: labels, papéis e área de toque
impact: HIGH
tags: accessibility
---

## Acessibilidade

Todo elemento tocável tem `accessibilityRole` e `accessibilityLabel` quando não há texto visível, e área de toque mínima de 44x44 pt. Estado (`selected`, `disabled`, `busy`) vai em `accessibilityState`.

**Errado:**

```tsx
<TouchableOpacity onPress={remove}>
  <TrashIcon width={16} height={16} />
</TouchableOpacity>
```

**Certo:**

```tsx
<Pressable
  accessibilityRole="button"
  accessibilityLabel={t('orders.remove')}
  hitSlop={14}
  className="h-11 w-11 items-center justify-center"
  onPress={remove}
>
  <TrashIcon width={16} height={16} />
</Pressable>
```

Use `Pressable` em vez de `TouchableOpacity`. Texto respeita o tamanho de fonte do sistema (não trave `allowFontScaling`). Regras web equivalentes em `frontend-react` (`a11y-`).
