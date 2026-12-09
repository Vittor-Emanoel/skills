---
title: Teste autoexplicativo, em inglês, sem comentários
impact: HIGH
tags: testing, naming, comments
---

## Teste autoexplicativo

A descrição do `it` diz o comportamento esperado em inglês, e o corpo se lê sozinho: arrange, act e assert separados por uma linha em branco, sem comentários marcando as etapas.

**Errado:**

```ts
describe('formatCurrency', () => {
  it('teste 1', () => {
    // Arrange
    const valor = 1000
    // Act
    const result = formatCurrency(valor)
    // Assert
    expect(result).toBe('R$ 1.000,00')
  })
})
```

**Certo:**

```ts
describe('formatCurrency', () => {
  it('formats cents as BRL with thousand separators', () => {
    const result = formatCurrency(100000)

    expect(result).toBe('R$ 1.000,00')
  })

  it('returns zero for negative values', () => {
    expect(formatCurrency(-50)).toBe('R$ 0,00')
  })
})
```

Um comportamento por `it`. Dados de teste com nomes que mostram a intenção (`expiredToken`, `emptyCart`) e uma factory quando o objeto é grande. Strings esperadas que são saída real do produto (como o valor formatado acima) são o único lugar onde texto em outro idioma aparece no teste.
