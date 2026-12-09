---
title: Componente novo começa pela composição; sem composição, poucas props
impact: HIGH
tags: components, composition, api-design, props
---

## Composição primeiro

Ao criar um componente, a primeira pergunta é se ele pode ser uma composição (`Card.Root`/`Card.Header`/`Card.Body`, ou partes recebidas por `children`). Só quando não couber composição ele vira um componente com props, e aí com poucas props: cada uma é um dado que o componente realmente precisa, e não um pedaço de conteúdo ou um interruptor de comportamento.

Cada prop booleana dobra as combinações possíveis, e muitas delas não fazem sentido (`isCompact` + `isExpanded`). Prop que só repassa conteúdo para uma área (`headerTitle`, `footerAction`) é uma parte da composição disfarçada.

**Errado:**

```tsx
<Card
  showHeader
  showFooter
  isCompact
  hasBorder
  headerTitle="Orders"
  footerAction={<Button>View all</Button>}
  isLoading={isLoading}
/>
```

**Certo:**

```tsx
<Card variant="compact">
  <Card.Header>Orders</Card.Header>
  <Card.Body>{content}</Card.Body>
  <Card.Footer>
    <Button>View all</Button>
  </Card.Footer>
</Card>
```

Sinais de alerta: mais de cinco props, três ou mais booleanas, props de conteúdo por área, ou um objeto inteiro repassado para vários níveis abaixo. Componente que faz duas coisas diferentes conforme uma flag vira dois componentes. Se os filhos precisam de state compartilhado, o Root expõe esse state por context interno, como fazem Radix e Base UI.
