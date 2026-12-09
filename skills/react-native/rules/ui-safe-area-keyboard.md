---
title: Safe area e teclado tratados em toda tela
impact: HIGH
tags: layout, keyboard
---

## Safe area e teclado

Toda tela respeita a safe area (notch, barra de gestos) e o teclado não pode cobrir o campo em foco. Use `react-native-safe-area-context` e `KeyboardAvoidingView` (ou `react-native-keyboard-controller` quando o projeto já usa) em formulários.

**Errado:**

```tsx
<View className="flex-1 pt-10">
  <TextInput placeholder="Email" />
  <Button title="Save" onPress={save} />
</View>
```

**Certo:**

```tsx
<SafeAreaView className="flex-1">
  <KeyboardAvoidingView behavior={Platform.OS === 'ios' ? 'padding' : undefined} className="flex-1">
    <ScrollView keyboardShouldPersistTaps="handled" contentContainerClassName="p-4">
      <TextInput placeholder="Email" />
      <Button title="Save" onPress={save} />
    </ScrollView>
  </KeyboardAvoidingView>
</SafeAreaView>
```

Padding fixo para "desviar do notch" (`pt-10`) quebra em outros aparelhos. `keyboardShouldPersistTaps="handled"` evita o primeiro toque só fechar o teclado.
