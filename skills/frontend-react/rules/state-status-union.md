---
title: Estado de fluxo como union discriminada
impact: CRITICAL
tags: state, typescript, discriminated-union
---

## Estado de fluxo como union discriminada

Vários booleanos independentes (`isLoading`, `isError`, `isSuccess`) permitem combinações impossíveis, como carregando e com erro ao mesmo tempo, e cada consumidor precisa adivinhar a precedência. Uma union com campo `status` torna cada estado explícito e faz o TypeScript exigir o dado certo em cada um.

**Errado:**

```tsx
const [isLoading, setIsLoading] = useState(false)
const [isError, setIsError] = useState(false)
const [error, setError] = useState<string>()
const [data, setData] = useState<Report>()
```

**Certo:**

```tsx
type UploadState =
  | { status: 'idle' }
  | { status: 'uploading'; progress: number }
  | { status: 'error'; error: string }
  | { status: 'done'; report: Report }

const [state, setState] = useState<UploadState>({ status: 'idle' })
```

Para server state, a lib de query já entrega esse status (`data-query-library`); use o dela em vez de recriar.
