---
title: Teste de comportamento com Vitest + React Testing Library
impact: HIGH
tags: testing, vitest, testing-library, msw
---

## Testes de comportamento

Todo componente, controller hook e util novo vem com teste unitário em Vitest + React Testing Library, ao lado do arquivo (`Login.test.tsx`, `useLoginController.test.ts`). O teste interage como o usuário: busca por role, label e texto, age com `userEvent` e verifica o que aparece na tela, nunca state interno ou nome de classe.

**Errado:**

```tsx
it('works', () => {
  const { container } = render(<Login />)
  fireEvent.change(container.querySelector('#email')!, { target: { value: 'a@a.com' } })
  expect(container.querySelector('.error')).toBeNull()
  expect(container).toMatchSnapshot()
})
```

**Certo:**

```tsx
it('shows a validation error when the email is invalid', async () => {
  const user = userEvent.setup()
  render(<Login />)

  await user.type(screen.getByLabelText('Email'), 'invalid')
  await user.click(screen.getByRole('button', { name: 'Sign in' }))

  expect(await screen.findByText('Invalid email')).toBeInTheDocument()
})
```

Prioridade de query: `getByRole` > `getByLabelText` > `getByText` > `getByTestId`. API é mockada na fronteira de rede com MSW, não com mock da função de serviço. Hooks são testados com `renderHook`, utils com chamada direta. Cubra o caminho feliz, o erro e o estado vazio.
