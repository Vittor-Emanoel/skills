---
name: backend-csharp
description: Regras de código para backend C# / .NET com Clean Architecture, Controllers + MediatR (CQRS), Result pattern, Dapper (EF Core quando o projeto já usa), Unit of Work, Repository, Strategy, Factory e Hangfire. Use ao escrever, revisar, refatorar ou testar código C# de API, handlers, domínio, persistência ou jobs.
license: MIT
metadata:
  author: vittor-emanoel
  version: "0.2.0"
---

# Backend C#

Regras para backend C#, ordenadas por impacto. Cada regra existe porque o erro oposto aparece com frequência em código gerado por agente.

## Stack padrão

A solution (`.sln`/`.slnx`, `.csproj`, `Directory.Packages.props`) é a fonte da verdade: siga os pacotes, as versões e as convenções que já existem. Quando o projeto ainda não definiu, use:

- Estrutura: Clean Architecture (`Domain`, `Application`, `Infrastructure`, `Api`)
- Endpoints: Controllers (`[ApiController]`) que só despacham para o MediatR
- Casos de uso: MediatR com Commands e Queries (CQRS)
- Erros de regra de negócio: Result pattern; exceção só para o inesperado
- Dependências: interfaces injetadas pelo container (inversão de dependência + SOLID)
- Acesso a dados: Dapper para escrita e leitura (EF Core só quando o projeto já usa)
- Escrita: Repository + Unit of Work com transação explícita
- Leitura: método de leitura do repository ou read service Dapper, sempre retornando DTO
- Migrations: FluentMigrator
- Validação pura: DataAnnotations no DTO do request; regra de negócio na entidade/handler
- Tempo real: SignalR por trás de uma interface, disparado só depois do commit
- Jobs: Hangfire
- Testes: xUnit + Moq para unitários; Testcontainers + `WebApplicationFactory` para integração e e2e

## Como aplicar

1. Antes de escrever, leia a estrutura da solution e as regras CRITICAL e HIGH que tocam o que você vai mexer.
2. Todo handler, entidade com regra, strategy ou job novo sai acompanhado do teste (unitário; integração/e2e quando toca SQL ou endpoint).
3. Ao revisar, passe por todas as categorias. A revisão termina quando cada arquivo alterado foi checado contra cada regra aplicável e cada violação foi corrigida ou listada com o motivo de ficar.
4. Quando uma regra conflitar com um padrão já consolidado no projeto, siga o projeto e aponte o conflito.
5. Toda mudança precisa ser retrocompatível com a versão anterior em produção (`arch-backward-compatible`).
6. Termine com `dotnet build` sem erros nem warnings novos. Crie os testes, mas deixe a execução para o usuário: informe quais testes foram criados e o comando para rodá-los (`dotnet test`).

Para chamadas a APIs de terceiros, retry, timeout, rate limit e webhooks, use o skill `csharp-external-integrations`.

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
- `arch-dependency-inversion`: dependa de interfaces e consuma tudo do container
- `arch-solid`: SOLID no desenho de classes e interfaces
- `arch-backward-compatible`: toda mudança é retrocompatível (API, jobs, erros, banco)
- `arch-request-validation`: validação pura com DataAnnotations no DTO do request
- `arch-thin-controllers`: controller só monta o request, chama `Send` e mapeia o Result
- `arch-use-case-folders`: Application organizada por agregado e caso de uso
- `arch-layer-registration`: cada camada registra seus serviços num `AddX` próprio

### 3. CQRS e MediatR (HIGH)

- `cqrs-command-query-split`: command escreve pelo domínio; query lê pelo repository ou Dapper e devolve DTO
- `cqrs-one-handler-per-use-case`: handler não chama outro handler nem `Send`
- `cqrs-sealed-records`: commands, queries e DTOs como `sealed record` sempre que possível

### 4. Result pattern (HIGH)

- `result-errors-not-exceptions`: falha de regra de negócio retorna `Result`, não lança
- `result-error-catalog`: erros nomeados por agregado (`OrderErrors.NotFound`)
- `result-problem-details`: a Api converte o erro em ProblemDetails com o status certo

### 5. Persistência (HIGH)

- `data-aggregate-repositories`: um repository por agregado, com métodos de intenção
- `data-unit-of-work`: um commit por caso de uso; variante EF Core ou Dapper com repositories expostos pela Unit of Work
- `data-tenant-context`: tenant definido uma vez por escopo e todo acesso a dados filtrado por ele
- `data-dapper-reads`: leituras com Dapper, SQL parametrizado e projeção direta em DTO
- `data-atomic-operations`: escrita tudo ou nada, segura sob concorrência
- `data-notify-after-commit`: SignalR e efeitos externos só depois do commit, nunca dentro de transação
- `data-migrations`: migrations retrocompatíveis (expand/contract) e sem índice sem necessidade
- `data-ef-configurations`: só para projetos com EF Core; mapeamento em `IEntityTypeConfiguration<T>`, sem data annotations no domínio

### 6. Testes (HIGH)

- `test-handler-unit`: handler testado com xUnit + Moq, verificando o Result
- `test-self-explanatory`: nome do teste diz cenário e resultado, em inglês, sem comentários
- `test-integration-real-db`: integração e e2e com Testcontainers e `WebApplicationFactory`, sem mock de banco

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
- `cs-using-blocks`: `using (...) { }` sempre com bloco e chaves
- `cs-utf8-encoding`: UTF-8 sempre; nunca `Encoding.ASCII`

### 10. Hangfire (MEDIUM)

- `job-thin-dispatch`: job recebe ids e despacha um command
- `job-idempotent`: job pode rodar de novo sem efeito duplicado
- `job-client-abstraction`: enfileira por `IBackgroundJobClient`, recorrentes registrados num lugar só

## Detalhe das regras

Cada regra tem um arquivo em `rules/<id>.md` com o motivo, exemplo errado, exemplo certo e exceções. Leia o arquivo quando a referência rápida não resolver o caso, por exemplo `rules/arch-thin-controllers.md`.
