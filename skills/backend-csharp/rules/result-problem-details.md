---
title: A Api converte o erro em ProblemDetails com o status certo
impact: HIGH
tags: result-pattern, problem-details, http
---

## Result para HTTP num lugar só

O mapeamento de `ErrorType` para status HTTP fica numa única extensão na camada `Api`. Cada controller decidir o status com `if`/`switch` gera respostas inconsistentes (404 num endpoint, 400 noutro para o mesmo erro).

**Errado:**

```csharp
if (result.IsFailure)
{
    if (result.Error.Code.Contains("NotFound")) return NotFound(result.Error.Description);
    return BadRequest(result.Error);
}
```

**Certo:**

```csharp
namespace Company.Product.Api.Extensions;

public static class ResultExtensions
{
    public static IActionResult ToProblem(this ControllerBase controller, Error error)
    {
        var status = error.Type switch
        {
            ErrorType.Validation => StatusCodes.Status400BadRequest,
            ErrorType.NotFound => StatusCodes.Status404NotFound,
            ErrorType.Conflict => StatusCodes.Status409Conflict,
            ErrorType.Forbidden => StatusCodes.Status403Forbidden,
            ErrorType.Failure => StatusCodes.Status500InternalServerError,
            _ => throw new UnreachableException($"Unhandled error type {error.Type}"),
        };

        return controller.Problem(statusCode: status, title: error.Code, detail: error.Description);
    }

    public static IActionResult Match<T>(this Result<T> result, Func<T, IActionResult> onSuccess, Func<Error, IActionResult> onFailure) =>
        result.IsSuccess ? onSuccess(result.Value) : onFailure(result.Error!);
}
```

Erros de validação vão em `ValidationProblemDetails` com o dicionário `errors` por campo. Registre `AddProblemDetails()` e um `IExceptionHandler` global para que exceções também saiam como ProblemDetails.
