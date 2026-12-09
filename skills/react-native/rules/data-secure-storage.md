---
title: Segredos no SecureStore, preferências no MMKV/AsyncStorage
impact: CRITICAL
tags: security, storage
---

## Armazenamento local

Token, refresh token e qualquer segredo ficam no `expo-secure-store` (Keychain/Keystore). `AsyncStorage` é texto puro no disco. Preferências e cache não sensíveis usam MMKV (ou AsyncStorage se o projeto já usa).

**Errado:**

```ts
await AsyncStorage.setItem('accessToken', token)
```

**Certo:**

```ts
await SecureStore.setItemAsync('accessToken', token)
const token = await SecureStore.getItemAsync('accessToken')
await SecureStore.deleteItemAsync('accessToken')
```

Logout apaga tudo o que é do usuário (SecureStore, cache do query client, MMKV). Nunca logue token nem coloque em URL.
