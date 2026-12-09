---
name: backend-csharp
description: Regras de código para backend C# / .NET com Clean Architecture, Controllers + MediatR (CQRS), Result pattern, EF Core + Dapper, Unit of Work, Repository, Strategy, Factory e Hangfire. Use ao escrever, revisar, refatorar ou testar código C# de API, handlers, domínio, persistência ou jobs.
license: MIT
metadata:
  author: vittor-emanoel
  version: "0.1.0"
---

# Backend C#

Regras para backend C#, ordenadas por impacto. Cada regra existe porque o erro oposto aparece com frequência em código gerado por agente.

## Stack padrão

A solution (`.sln`/`.slnx`, `.csproj`, `Directory.Packages.props`) é a fonte da verdade: siga os pacotes, as versões e as convenções que já existem. Quando o projeto ainda não definiu, use:

- Estrutura: Clean Architecture (`Domain`, `Application`, `Infrastructure`, `Api`)
- Endpoints: Controllers (`[ApiController]`) que só despacham para o MediatR
- Casos de uso: MediatR com Commands e Queries (CQRS)
- Erros de regra de negócio: Result pattern; exceção só para o inesperado
- Escrita: EF Core atrás de Repository + Unit of Work
- Leitura: Dapper com SQL parametrizado, retornando DTOs
- Validação: FluentValidation num pipeline behavior do MediatR
- Jobs: Hangfire
- Testes: xUnit + Moq

## Como aplicar

1. Antes de escrever, leia a estrutura da solution e as regras CRITICAL e HIGH que tocam o que você vai mexer.
2. Todo handler, entidade com regra, strategy ou job novo sai acompanhado do teste unitário.
3. Ao revisar, passe por todas as categorias. A revisão termina quando cada arquivo alterado foi checado contra cada regra aplicável e cada violação foi corrigida ou listada com o motivo de ficar.
4. Quando uma regra conflitar com um padrão já consolidado no projeto, siga o projeto e aponte o conflito.
5. Termine rodando `dotnet build` e `dotnet test` sem erros nem warnings novos.

Para assuntos fora do escopo destas regras, use os especialistas do [dotnet/skills](https://github.com/dotnet/skills) quando estiverem instalados: `dotnet-webapi` (semântica HTTP e OpenAPI), `optimizing-ef-core-queries` (performance de EF Core), `test-anti-patterns` (revisão de testes) e `csharp-refactoring`. Estas regras prevalecem onde houver conflito de estilo.

## Categorias por prioridade

| Prioridade | Categoria | Impacto | Prefixo |
|---|---|---|---|
| 1 | Código limpo | CRITICAL | `clean-` |
| 2 | Arquitetura | CRITICAL | `arch-` |
| 3 | CQRS e MediatR | HIGH | `cqrs-` |
| 4 | Result pattern | HIGH | `result-` |
| 5 | Persistência | HIGH | `data-` |
| 6 | Testes | HIGH | `test-` |
| 7 | Domínio | MEDIUM-HIGH | `domain-` |
| 8 | Design patterns | MEDIUM-HIGH | `pattern-` |
| 9 | C# e async | MEDIUM | `cs-` |
| 10 | Hangfire | MEDIUM | `job-` |

## Referência rápida

### 1. Código limpo (CRITICAL)

- `clean-simple-names`: nomes curtos e diretos, no vocabulário do domínio
- `clean-english-only`: identificadores, mensagens, logs, códigos de erro e testes em inglês
- `clean-no-comments`: código autoexplicativo, sem comentários nem XML docs que repetem o nome
- `clean-inline-linq`: LINQ e checagens simples inline; helper reutilizável vai para a camada certa
- `clean-early-return`: guard clauses e retorno cedo no lugar de `if` aninhado

### 2. Arquitetura (CRITICAL)

- `arch-layer-dependencies`: dependências apontam para dentro (Api → Application → Domain; Infrastructure implementa)
- `arch-thin-controllers`: controller só monta o request, chama `Send` e mapeia o Result
- `arch-use-case-folders`: Application organizada por agregado e caso de uso
- `arch-layer-registration`: cada camada registra seus serviços num `AddX` próprio

### 3. CQRS e MediatR (HIGH)

- `cqrs-command-query-split`: command escreve pelo domínio; query lê com Dapper e devolve DTO
- `cqrs-one-handler-per-use-case`: handler não chama outro handler nem `Send`
- `cqrs-validation-pipeline`: validação de entrada em validator + pipeline behavior
- `cqrs-sealed-records`: commands, queries e DTOs como `sealed record`

### 4. Result pattern (HIGH)

- `result-errors-not-exceptions`: falha de regra de negócio retorna `Result`, não lança
- `result-error-catalog`: erros nomeados por agregado (`OrderErrors.NotFound`)
- `result-problem-details`: a Api converte o erro em ProblemDetails com o status certo

### 5. Persistência (HIGH)

- `data-aggregate-repositories`: um repository por agregado, com métodos de intenção
- `data-unit-of-work`: o handler confirma uma vez pela Unit of Work; repository não salva
- `data-dapper-reads`: leituras com Dapper, SQL parametrizado e projeção direta em DTO
- `data-ef-configurations`: mapeamento em `IEntityTypeConfiguration<T>`, sem data annotations no domínio

### 6. Testes (HIGH)

- `test-handler-unit`: handler testado com xUnit + Moq, verificando o Result
- `test-self-explanatory`: nome do teste diz cenário e resultado, em inglês, sem comentários
- `test-integration-real-db`: queries Dapper e repositories testados contra banco real

### 7. Domínio (MEDIUM-HIGH)

- `domain-rich-entities`: entidade protege suas invariantes com construtor fechado e métodos de comportamento
- `domain-factory-method`: criação com regra passa por `Create` que devolve `Result`

### 8. Design patterns (MEDIUM-HIGH)

- `pattern-on-demand`: padrão e interface só quando existe variação real ou fronteira de I/O
- `pattern-strategy`: comportamento que varia por tipo vira strategy resolvida por DI
- `pattern-factory`: escolha de implementação centralizada numa factory

### 9. C# e async (MEDIUM)

- `cs-async-all-the-way`: `await` em toda a cadeia, `CancellationToken` repassado
- `cs-nullable-honest`: nullable habilitado, sem `!` para calar o compilador
- `cs-modern-syntax`: file-scoped namespace, primary constructor, collection expressions
- `cs-sealed-by-default`: classes `sealed` e membros `private` por padrão

### 10. Hangfire (MEDIUM)

- `job-thin-dispatch`: job recebe ids e despacha um command
- `job-idempotent`: job pode rodar de novo sem efeito duplicado
- `job-client-abstraction`: enfileira por `IBackgroundJobClient`, recorrentes registrados num lugar só

## Detalhe das regras

Cada regra tem um arquivo em `rules/<id>.md` com o motivo, exemplo errado, exemplo certo e exceções. Leia o arquivo quando a referência rápida não resolver o caso, por exemplo `rules/arch-thin-controllers.md`.
