---
title: key vem do id do item
impact: CRITICAL
tags: state, lists, key
---

## key vem do id do item

A `key` diz ao React qual elemento é qual entre renders. Índice como key associa o state interno (input digitado, item expandido, foco) à posição, então ao inserir, remover ou reordenar, o state vai parar no item errado. Key gerada no render (`Math.random()`, `crypto.randomUUID()`) remonta tudo a cada render.

**Errado:**

```tsx
{items.map((item, i) => <Row key={i} item={item} />)}
{items.map((item) => <Row key={Math.random()} item={item} />)}
```

**Certo:**

```tsx
{items.map((item) => <Row key={item.id} item={item} />)}
```

Se os itens não têm id (ex.: linhas adicionadas num form), gere o id no momento da criação e guarde junto com o item. Índice só é aceitável em lista estática que nunca muda de ordem nem de tamanho.
