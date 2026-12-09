---
title: Vertical slice: uma pasta por caso de uso
impact: CRITICAL
tags: architecture
---

## Vertical slice

O código se agrupa por feature e caso de uso, não por camada técnica. Tudo que um caso de uso precisa (rota, schema, handler, repository, teste) fica na mesma pasta. Código compartilhado só sobe para `shared/` quando dois slices realmente o usam.

**Errado:**

```
src/
  controllers/orders.controller.ts
  services/orders.service.ts
  repositories/orders.repository.ts
  schemas/orders.schema.ts
```

**Certo:**

```
src/
  features/
    orders/
      create-order/
        route.ts
        schema.ts
        handler.ts
        repository.ts
        create-order.test.ts
      cancel-order/
        ...
  shared/
    db/  cache/  search/  errors/  http/
  config/env.ts
  app.ts
  server.ts
```

Se o projeto já tem outra organização, siga o projeto e aponte o conflito. Um slice não importa de outro slice; o que é comum vai para `shared/` ou para uma pasta de domínio da feature.
