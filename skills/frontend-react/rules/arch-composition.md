---
title: Composição e variantes explícitas no lugar de pilhas de props booleanas
impact: HIGH
tags: components, composition, api-design
---

## Composição no lugar de props booleanas

Cada prop booleana dobra as combinações possíveis, e muitas delas não fazem sentido (`isCompact` + `isExpanded`). Quando um componente cresce por flags, divida em partes compostas via `children` ou numa prop `variant` com union.

**Errado:**

```tsx
<Card
  showHeader
  showFooter
  isCompact
  hasBorder
  headerTitle="Pedidos"
  footerAction={<Button>Ver todos</Button>}
  isLoading={isLoading}
/>
```

**Certo:**

```tsx
<Card variant="compact">
  <Card.Header>Pedidos</Card.Header>
  <Card.Body>{content}</Card.Body>
  <Card.Footer>
    <Button>Ver todos</Button>
  </Card.Footer>
</Card>
```

Sinal de alerta: três ou mais props booleanas, ou props como `headerTitle`/`footerAction` que só repassam conteúdo para uma área. Componente que faz duas coisas diferentes conforme uma flag vira dois componentes.
