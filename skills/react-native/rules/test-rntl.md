---
title: Testes com Jest e React Native Testing Library, pelo comportamento
impact: HIGH
tags: testing, rntl, jest
---

## Testes

Componentes e hooks de controle são testados com Jest + `@testing-library/react-native` (o runner de RN é Jest; use Vitest só se o projeto já o usa). Consulte pelo que o usuário vê (`getByRole`, `getByText`, `getByLabelText`), não por `testID` ou estado interno; interaja com `userEvent`. A API entra por MSW ou por um fake injetado.

**Errado:**

```tsx
const { UNSAFE_getByType } = render(<OrderScreen />)
expect(UNSAFE_getByType(OrderRow).props.order.id).toBe('1')
```

**Certo:**

```tsx
it('cancels the order after confirming', async () => {
  const user = userEvent.setup()
  renderWithProviders(<OrderScreen id="1" />)

  await user.press(await screen.findByRole('button', { name: 'Cancel order' }))
  await user.press(screen.getByRole('button', { name: 'Confirm' }))

  expect(await screen.findByText('Canceled')).toBeOnTheScreen()
})
```

Nomes de teste em inglês, sem comentários, autoexplicativos (`frontend-react`, regra `test-`). Módulos nativos são mockados em um arquivo de setup, uma vez. Crie os testes, mas não rode a suíte: informe quais foram criados e o comando para rodá-los. Fluxos ponta a ponta no aparelho (Maestro/Detox) só quando o projeto já usa.
