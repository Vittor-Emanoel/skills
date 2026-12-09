---
title: Nomes de classe completos e literais
impact: MEDIUM-HIGH
tags: tailwind, dynamic-classes, purge
---

## Nomes de classe completos

O Tailwind gera CSS só para classes que encontra escritas por inteiro no código-fonte. Uma classe montada em runtime (`bg-${color}-500`) não existe no CSS final e o estilo some sem nenhum erro.

**Errado:**

```tsx
<span className={`bg-${color}-100 text-${color}-700`} />
<div className={`w-[${width}px]`} />
```

**Certo:**

```tsx
const badgeColor = {
  green: 'bg-green-100 text-green-700',
  red: 'bg-red-100 text-red-700',
  amber: 'bg-amber-100 text-amber-700',
} satisfies Record<BadgeColor, string>

<span className={badgeColor[color]} />

// valor contínuo vindo de dado: CSS variable ou style
<div className="w-(--bar-width)" style={{ '--bar-width': `${pct}%` } as CSSProperties} />
```

`safelist` é último recurso, para classes que vêm de CMS ou banco.
