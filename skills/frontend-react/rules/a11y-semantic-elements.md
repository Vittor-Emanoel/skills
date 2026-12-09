---
title: button, a e label no lugar de div clicável
impact: MEDIUM
tags: accessibility, semantics, html
---

## Elementos semânticos

Uma `div` com `onClick` não recebe foco pelo teclado, não responde a Enter/Espaço e não é anunciada como botão por leitor de tela. O elemento nativo já traz tudo isso.

**Errado:**

```tsx
<div onClick={onDelete} className="cursor-pointer">Excluir</div>
<span onClick={() => navigate('/orders')}>Pedidos</span>
```

**Certo:**

```tsx
<button type="button" onClick={onDelete}>Excluir</button>
<Link to="/orders">Pedidos</Link>
```

A regra prática: ação vira `<button>` (com `type` explícito dentro de forms) e navegação vira `<a>`/`<Link>`. Para componentes interativos complexos (dialog, combobox, menu, tabs), use os primitivos acessíveis já adotados no projeto (Radix, React Aria, Base UI) em vez de montar à mão.
