---
title: Em app multi-idioma, todo texto visível passa por t()
impact: MEDIUM
tags: i18n, copy, translations
---

## Texto via i18n

Quando o projeto usa i18n, todo texto que o usuário vê (labels, botões, placeholders, toasts, mensagens de validação, `aria-label`, `alt`) vem de uma chave de tradução. Texto escrito direto no JSX não é traduzido e some das revisões de tradução.

**Errado:**

```tsx
<button>Salvar</button>
toast.success('Saved successfully')
z.string().min(8, 'Senha muito curta')
```

**Certo:**

```tsx
const { t } = useTranslation()

<button>{t('common.save')}</button>
toast.success(t('profile.saveSuccess'))
z.string().min(8, t('auth.passwordTooShort'))
```

Chaves em inglês, em camelCase, agrupadas por tela ou domínio (`auth.`, `orders.`, `common.`). Use interpolação e plural da lib (`t('orders.count', { count })`) em vez de concatenar strings. Para adicionar chaves, veja `i18n-append-keys`.
