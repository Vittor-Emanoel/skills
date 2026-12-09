---
title: Forms com react-hook-form + schema zod
impact: MEDIUM
tags: forms, react-hook-form, zod, validation
---

## Forms com react-hook-form + zod

Um `useState` por campo, validação manual no submit e mensagem de erro montada à mão geram re-render a cada tecla e regras de validação duplicadas. Defina o schema uma vez, derive o tipo e deixe o react-hook-form cuidar de estado, erros e submit.

**Errado:**

```tsx
const [email, setEmail] = useState('')
const [password, setPassword] = useState('')
const [errors, setErrors] = useState<Record<string, string>>({})

function handleSubmit(e: FormEvent) {
  e.preventDefault()
  if (!email.includes('@')) setErrors({ email: 'Invalid email' })
}
```

**Certo:**

```tsx
const LoginSchema = z.object({
  email: z.email('Invalid email'),
  password: z.string().min(8, 'Must be at least 8 characters'),
})
type LoginInput = z.infer<typeof LoginSchema>

const form = useForm<LoginInput>({ resolver: zodResolver(LoginSchema) })
const login = useLogin()

<form onSubmit={form.handleSubmit((values) => login.mutate(values))}>
  <Field label="Email" error={form.formState.errors.email?.message}>
    <input type="email" {...form.register('email')} />
  </Field>
  <button type="submit" disabled={login.isPending}>Sign in</button>
</form>
```

Quando o backend valida o mesmo payload, compartilhe o schema se houver pacote comum. Erros do servidor voltam para o campo com `form.setError`.
