---
title: Imagens com expo-image, tamanho certo e cache
impact: HIGH
tags: images, performance
---

## Imagens

Use `expo-image` (cache em disco, placeholder, transição) no lugar de `Image` do RN para imagem remota. Peça ao servidor o tamanho que a tela usa; baixar 4000px para mostrar 80px gasta rede e memória.

**Errado:**

```tsx
<Image source={{ uri: user.photoUrl }} style={{ width: 80, height: 80 }} />
```

**Certo:**

```tsx
<Image
  source={{ uri: `${user.photoUrl}?w=160&h=160` }}
  className="h-20 w-20 rounded-full"
  contentFit="cover"
  placeholder={{ blurhash: user.photoBlurhash }}
  cachePolicy="memory-disk"
/>
```

Imagem local vem de `require`/import com resolução `@2x/@3x`. Ícones são SVG ou fonte de ícones, não PNG gigante.
