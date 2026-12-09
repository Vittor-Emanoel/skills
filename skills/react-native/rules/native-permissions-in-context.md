---
title: Permissões pedidas no momento de uso, com plano para a recusa
impact: HIGH
tags: permissions, ux
---

## Permissões

Peça permissão (câmera, localização, notificação, fotos) quando o usuário aciona a função que precisa dela, não no início do app. Trate os três resultados: concedida, negada (pode pedir de novo) e bloqueada (só nas configurações). Descreva o motivo no `app.json`/`Info.plist`.

**Errado:**

```tsx
useEffect(() => {
  Camera.requestCameraPermissionsAsync()
  Location.requestForegroundPermissionsAsync()
  Notifications.requestPermissionsAsync()
}, [])
```

**Certo:**

```tsx
const takePhoto = async () => {
  const permission = await ImagePicker.requestCameraPermissionsAsync()
  if (!permission.granted) {
    if (!permission.canAskAgain) openSettingsPrompt()
    return
  }

  const result = await ImagePicker.launchCameraAsync({ quality: 0.7 })
  if (result.canceled) return
  upload(result.assets[0].uri)
}
```

Textos de justificativa em inglês nas chaves do projeto e traduzidos por i18n quando o projeto suporta.
