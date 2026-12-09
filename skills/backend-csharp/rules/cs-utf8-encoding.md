---
title: UTF-8 sempre; nunca Encoding.ASCII
impact: MEDIUM
tags: csharp, encoding, strings
---

## UTF-8

Use `Encoding.UTF8` (ou as APIs que já usam UTF-8 por padrão) para converter texto em bytes. `Encoding.ASCII` troca todo caractere fora de 0–127 por `?`: nomes com acento, `ç`, emoji e símbolos de moeda viram lixo, e hashes, assinaturas e tokens calculados sobre esses bytes passam a não bater.

**Errado:**

```csharp
var bytes = Encoding.ASCII.GetBytes(customer.Name);
var signature = HMACSHA256.HashData(key, Encoding.ASCII.GetBytes(payload));
var text = Encoding.ASCII.GetString(buffer);
```

**Certo:**

```csharp
var bytes = Encoding.UTF8.GetBytes(customer.Name);
var signature = HMACSHA256.HashData(key, Encoding.UTF8.GetBytes(payload));
var text = Encoding.UTF8.GetString(buffer);
```

Para escrever arquivo, `File.WriteAllTextAsync` já usa UTF-8 sem BOM. Para base64 de texto, converta com UTF-8 antes. Se um protocolo externo exige outro encoding, use o encoding exigido explicitamente (`Encoding.Latin1`) e documente no nome (`ToLatin1Bytes`), nunca ASCII por conveniência.
