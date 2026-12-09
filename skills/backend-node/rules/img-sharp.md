---
title: Imagens processadas com sharp, em stream e com limites
impact: MEDIUM
tags: sharp, images
---

## Imagens com sharp

Redimensionamento, conversão e otimização usam `sharp`. Valide tipo e tamanho antes de processar, limite as dimensões de entrada, processe em stream/buffer sem bloquear o event loop e nunca confie na extensão enviada.

**Errado:**

```ts
const buffer = fs.readFileSync(file.path)
await sharp(buffer).resize(800).toFile(`uploads/${file.originalname}`)
```

**Certo:**

```ts
const image = sharp(buffer, { limitInputPixels: 24_000_000 })
const meta = await image.metadata()
if (!meta.format || !['jpeg', 'png', 'webp'].includes(meta.format)) throw new AppError('invalid_image', 400)

const output = await image.rotate().resize({ width: 800, withoutEnlargement: true }).webp({ quality: 80 }).toBuffer()
await storage.put(`images/${randomUUID()}.webp`, output)
```

Nome de arquivo é gerado pelo servidor (nunca `originalname`). Imagem pesada ou em lote vai para fila, não para o request.
