---
title: Render condicional com ternário ou booleano explícito
impact: MEDIUM
tags: rendering, conditional, jsx
---

## Render condicional explícito

`{count && <Badge />}` renderiza `0` na tela quando `count` é zero, porque `0` é um valor renderizável (no React Native, crasha com "Text strings must be rendered within a <Text>"). Use ternário ou converta para booleano.

**Errado:**

```tsx
{items.length && <List items={items} />}
{user.unread && <Badge count={user.unread} />}
```

**Certo:**

```tsx
{items.length > 0 ? <List items={items} /> : null}
{user.unread > 0 && <Badge count={user.unread} />}
```

Com mais de dois ramos, use early return ou um `switch` fora do JSX, em vez de ternários aninhados.
