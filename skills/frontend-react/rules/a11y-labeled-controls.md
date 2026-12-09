---
title: Todo controle tem nome acessível
impact: MEDIUM
tags: accessibility, labels, aria
---

## Nome acessível

Input sem label e botão só com ícone não têm nome para leitor de tela e testes. `placeholder` não é label: some ao digitar e tem contraste baixo.

**Errado:**

```tsx
<input placeholder="Email" />
<button onClick={onClose}><XIcon /></button>
<img src={avatar} />
```

**Certo:**

```tsx
<label htmlFor="email">Email</label>
<input id="email" type="email" autoComplete="email" />

<button type="button" onClick={onClose} aria-label="Fechar">
  <XIcon aria-hidden />
</button>

<img src={avatar} alt={`Foto de ${user.name}`} />
<img src={divider} alt="" /> {/* decorativa */}
```

Use `useId()` para gerar ids de label/descrição em componentes reutilizáveis. Erros de campo ficam ligados ao input com `aria-describedby` e `aria-invalid`.
