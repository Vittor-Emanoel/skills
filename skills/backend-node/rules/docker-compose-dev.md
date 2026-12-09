---
title: Docker: imagem enxuta e compose com as dependências
impact: HIGH
tags: docker
---

## Docker

O `Dockerfile` usa multi-stage, imagem base com versão fixa, usuário sem privilégio e só as dependências de produção. O `docker-compose.yml` sobe as dependências do projeto (PostgreSQL ou MariaDB, Redis, OpenSearch) com healthcheck e volume; configuração vem de variáveis de ambiente validadas (`env-zod-validation`), nunca de valor fixo na imagem.

**Errado:**

```dockerfile
FROM node:latest
COPY . .
RUN npm install
ENV DATABASE_URL=postgres://root:root@db/app
CMD ["npm", "start"]
```

**Certo:**

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:22-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=build /app/dist ./dist
USER node
CMD ["node", "dist/server.js"]
```

```yaml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
    volumes:
      - pg:/var/lib/postgresql/data
  redis:
    image: redis:7-alpine
volumes:
  pg:
```

`.dockerignore` com `node_modules`, `.env`, `dist` e `.git`. Segredo nunca entra na imagem nem no compose versionado.
