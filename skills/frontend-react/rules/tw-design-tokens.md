---
title: Valores do tema; valor arbitrário só sem token equivalente
impact: MEDIUM-HIGH
tags: tailwind, design-tokens, theme
---

## Valores do tema

Valores arbitrários (`p-[13px]`, `text-[#3b82f6]`) e `style` inline com cor ou espaçamento fixo quebram a consistência visual, ignoram dark mode e não mudam quando o tema muda. Use a escala do tema e os tokens semânticos do projeto (`bg-background`, `text-muted-foreground`, `border-border`).

**Errado:**

```tsx
<div className="mt-[17px] rounded-[6px] bg-[#f4f4f5] text-[#71717a]" />
<p style={{ color: '#ef4444', marginTop: 12 }}>Error</p>
```

**Certo:**

```tsx
<div className="mt-4 rounded-md bg-muted text-muted-foreground" />
<p className="mt-3 text-destructive">Error</p>
```

Se o design pede um valor que se repete e não existe no tema, adicione um token (`@theme` no Tailwind v4, `theme.extend` no v3) em vez de repetir o valor arbitrário. Arbitrário isolado é aceitável para casos únicos, como `grid-cols-[200px_1fr]`. Layout é mobile-first: a classe sem prefixo vale para mobile e `md:`/`lg:` sobrescrevem.
