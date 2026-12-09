---
title: Chaves novas no final do arquivo, em todos os idiomas
impact: MEDIUM
tags: i18n, translations, merge-conflicts
---

## Chaves novas no final

Adicione chaves de tradução novas sempre no final do arquivo (ou no final do bloco da tela, se o arquivo for aninhado) e no mesmo commit em todos os idiomas. Inserir no meio ou reordenar chaves existentes gera conflito de merge com quem está mexendo no mesmo arquivo.

**Errado:**

```json
{
  "auth.signIn": "Sign in",
  "orders.empty": "No orders found",
  "auth.signUp": "Sign up",
  "orders.title": "Orders"
}
```

Inseriu `orders.empty` no meio, reordenou o arquivo e só atualizou `en.json`.

**Certo:**

`en.json`

```json
{
  "auth.signIn": "Sign in",
  "auth.signUp": "Sign up",
  "orders.title": "Orders",
  "orders.empty": "No orders found"
}
```

`pt-BR.json`

```json
{
  "auth.signIn": "Entrar",
  "auth.signUp": "Criar conta",
  "orders.title": "Pedidos",
  "orders.empty": "Nenhum pedido encontrado"
}
```

Antes de criar uma chave, procure se já existe uma com o mesmo texto e reutilize. Não reordene nem reformate o arquivo.
