---
title: Variantes de componente com cva
impact: MEDIUM-HIGH
tags: tailwind, cva, variants, design-system
---

## Variantes com cva

Ternários aninhados no `className` para tamanho × cor × estado ficam ilegíveis e deixam combinações sem tratar. `cva` declara as variantes num lugar só, tipa as props e define defaults.

**Errado:**

```tsx
<button
  className={`rounded ${size === 'sm' ? 'h-8 px-3 text-sm' : size === 'lg' ? 'h-12 px-6' : 'h-10 px-4'} ${
    variant === 'danger' ? 'bg-red-600 text-white' : variant === 'ghost' ? 'bg-transparent' : 'bg-primary text-white'
  }`}
/>
```

**Certo:**

```tsx
const buttonVariants = cva('inline-flex items-center rounded-md font-medium disabled:opacity-50', {
  variants: {
    variant: {
      primary: 'bg-primary text-primary-foreground hover:bg-primary/90',
      danger: 'bg-destructive text-white hover:bg-destructive/90',
      ghost: 'hover:bg-accent',
    },
    size: { sm: 'h-8 px-3 text-sm', md: 'h-10 px-4', lg: 'h-12 px-6' },
  },
  defaultVariants: { variant: 'primary', size: 'md' },
})

type ButtonProps = ComponentProps<'button'> & VariantProps<typeof buttonVariants>

export function Button({ variant, size, className, ...props }: ButtonProps) {
  return <button className={cn(buttonVariants({ variant, size }), className)} {...props} />
}
```

Antes de criar um componente base novo, procure em `components/ui/`: use o que já existe e estenda as variantes dele.
