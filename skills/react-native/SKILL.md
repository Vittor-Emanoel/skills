---
name: react-native
description: Regras de código para apps React Native com Expo e TypeScript: listas, estilo com NativeWind, performance, dados com TanStack Query, armazenamento seguro, navegação, permissões, compatibilidade de versões e testes. Use ao escrever, revisar, refatorar ou testar telas e componentes mobile.
license: MIT
metadata:
  author: vittor-emanoel
  version: "0.1.0"
---

# React Native

Regras específicas de mobile, ordenadas por impacto. As regras gerais de React (nomes simples, sem comentários, inglês, lógica em hooks, estado, i18n, composição, headless) vivem no skill `frontend-react` e valem aqui também: carregue-o junto.

## Stack padrão

`package.json`, `app.json` e a estrutura de pastas são a fonte da verdade: siga as libs e convenções que já existem. Quando o projeto ainda não definiu, use:

- Expo + TypeScript estrito, com expo-router (ou React Navigation se já usa)
- Estilo: NativeWind (Tailwind)
- Dado do servidor: TanStack Query + zod na borda
- Armazenamento: expo-secure-store (segredos), MMKV (preferências)
- Imagens: expo-image; animações: Reanimated
- Testes: Jest + React Native Testing Library

## Como aplicar

1. Antes de escrever, leia a estrutura do app e as regras CRITICAL e HIGH que tocam o que você vai mexer; para regras de React em geral, use `frontend-react`.
2. Todo componente, hook ou util novo sai acompanhado do teste.
3. Ao revisar, passe por todas as categorias. A revisão termina quando cada arquivo alterado foi checado contra cada regra aplicável e cada violação foi corrigida ou listada com o motivo de ficar.
4. Quando uma regra conflitar com um padrão já consolidado no projeto, siga o projeto e aponte o conflito.
5. Toda mudança precisa funcionar com versões antigas do app em circulação (`compat-old-app-versions`).
6. Termine com `tsc --noEmit` e lint sem erros. Crie os testes, mas deixe a execução para o usuário: informe quais testes foram criados e o comando para rodá-los.

## Categorias por prioridade

| Prioridade | Categoria | Impacto | Prefixo |
|---|---|---|---|
| 1 | Dados e segurança | CRITICAL | `data-`, `env-` |
| 2 | Compatibilidade | CRITICAL | `compat-` |
| 3 | UI e layout | HIGH | `ui-` |
| 4 | Performance | HIGH | `perf-` |
| 5 | Navegação e plataforma | HIGH | `nav-`, `native-` |
| 6 | Acessibilidade e testes | HIGH | `a11y-`, `test-` |

## Referência rápida

Cada regra completa, com exemplo errado e certo, está em `rules/<id>.md`.

### Dados e segurança (`data-`, `env-`)
- `data-tanstack-query`: Dado do servidor com TanStack Query, não useEffect + useState
- `data-parse-api-responses`: Respostas da API validadas com zod na borda
- `data-secure-storage`: Segredos no SecureStore, preferências no MMKV/AsyncStorage
- `env-public-vars`: Variáveis EXPO_PUBLIC são públicas: nada de segredo no app

### Compatibilidade (`compat-`)
- `compat-old-app-versions`: Compatível com versões antigas do app e com OTA

### UI e layout (`ui-`)
- `ui-virtualized-lists`: Listas longas com FlatList/FlashList, nunca map dentro de ScrollView
- `ui-nativewind-styling`: Estilo com Tailwind (NativeWind), sem objetos de style inline
- `ui-safe-area-keyboard`: Safe area e teclado tratados em toda tela
- `ui-platform-differences`: Diferença entre iOS e Android isolada e explícita

### Performance (`perf-`)
- `perf-stable-list-items`: Itens de lista estáveis: renderItem leve e componente memoizado
- `perf-expo-image`: Imagens com expo-image, tamanho certo e cache
- `perf-animations-ui-thread`: Animações no thread de UI com Reanimated

### Navegação e plataforma (`nav-`, `native-`)
- `nav-typed-routes`: Navegação tipada, rotas e params declarados
- `native-permissions-in-context`: Permissões pedidas no momento de uso, com plano para a recusa

### Acessibilidade e testes (`a11y-`, `test-`)
- `a11y-labels-touch-targets`: Acessibilidade: labels, papéis e área de toque
- `test-rntl`: Testes com Jest e React Native Testing Library, pelo comportamento
