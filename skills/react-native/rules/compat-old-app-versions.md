---
title: Compatível com versões antigas do app e com OTA
impact: CRITICAL
tags: compatibility, release
---

## Versões antigas do app

Usuários demoram semanas para atualizar, e updates OTA (EAS Update) só valem para o mesmo runtime nativo. Toda mudança de API ou de storage precisa funcionar com o app antigo e o novo ao mesmo tempo: API só adiciona campos, o app novo tolera a ausência deles, e mudança de formato guardado localmente migra o valor antigo em vez de ler como se já fosse o novo.

**Errado:**

```ts
const settings = JSON.parse(storage.getString('settings')!)
const theme = settings.appearance.theme
```

**Certo:**

```ts
const stored = storage.getString('settings')
const parsed = settingsSchema.safeParse(stored ? JSON.parse(stored) : {})
const theme = parsed.success ? parsed.data.appearance?.theme ?? 'system' : 'system'
```

Mudança que exige módulo nativo novo exige build novo (não OTA). Endpoint que o app antigo usa só é removido depois que a versão mínima suportada sobe (force update com tela de aviso).
