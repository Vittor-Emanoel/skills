---
title: Componentes interativos sobre primitivos headless
impact: HIGH
tags: components, headless, radix, base-ui, accessibility
---

## Primitivos headless

Dialog, dropdown, select, popover, tooltip, tabs, accordion, checkbox, switch e combobox são construídos sobre uma lib headless (Radix, Base UI, Headless UI, React Aria), estilizados com Tailwind. Implementar à mão com `useState` + `div` deixa de fora foco preso, ESC, navegação por teclado, ARIA e portal, e cada um sai de um jeito.

**Errado:**

```tsx
export function Modal({ open, onClose, children }: Props) {
  if (!open) return null
  return (
    <div className="fixed inset-0 bg-black/50" onClick={onClose}>
      <div className="rounded-lg bg-white p-6" onClick={(e) => e.stopPropagation()}>
        {children}
      </div>
    </div>
  )
}
```

**Certo:**

```tsx
import * as Dialog from '@radix-ui/react-dialog'

export function Modal({ open, onOpenChange, title, children }: Props) {
  return (
    <Dialog.Root open={open} onOpenChange={onOpenChange}>
      <Dialog.Portal>
        <Dialog.Overlay className="fixed inset-0 bg-black/50" />
        <Dialog.Content className="fixed top-1/2 left-1/2 -translate-1/2 rounded-lg bg-background p-6">
          <Dialog.Title>{title}</Dialog.Title>
          {children}
        </Dialog.Content>
      </Dialog.Portal>
    </Dialog.Root>
  )
}
```

Use a lib que o projeto já tem. Se não tiver nenhuma, prefira Radix ou Base UI. Antes de criar, procure em `components/ui`: se o componente já existe (shadcn, por exemplo), use e estenda.
