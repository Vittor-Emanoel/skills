---
title: type Props, função comum, ComponentProps para wrappers
impact: CRITICAL
tags: typescript, props, components
---

## Tipagem de props

Declare props com `type`, desestruture na assinatura e use declaração de função comum. Componente que embrulha um elemento nativo estende `ComponentProps<'el'>` e repassa o resto, assim aceita `aria-*`, `onClick`, `ref` (React 19) etc. sem redeclarar.

**Errado:**

```tsx
const Button: React.FC<any> = (props) => (
  <button onClick={props.onClick} className={props.className}>{props.children}</button>
)

interface InputProps { value: string; onChange: (v: any) => void; placeholder?: string }
```

**Certo:**

```tsx
type ButtonProps = ComponentProps<'button'> & {
  variant?: 'primary' | 'ghost'
}

export function Button({ variant = 'primary', className, ...props }: ButtonProps) {
  return <button className={cn(buttonVariants({ variant }), className)} {...props} />
}
```

Callbacks têm nome de evento (`onSelect`, `onChange`) e tipo de argumento concreto. `children` só entra no tipo quando o componente renderiza children (`PropsWithChildren` ou `children: ReactNode`).
