---
title: Falha de regra de negócio retorna Result, não lança
impact: HIGH
tags: result-pattern, errors, exceptions
---

## Result no lugar de exceção

Falha esperada (não encontrado, estado inválido, conflito, validação) faz parte do contrato do método: retorne `Result`/`Result<T>`. Exceção fica para o que é inesperado ou erro de programação (banco fora, argumento nulo, bug). Lançar para controlar fluxo esconde os caminhos de falha da assinatura, custa caro e acaba em `catch` genérico.

**Errado:**

```csharp
public async Task<Guid> Handle(CancelOrderCommand request, CancellationToken ct)
{
    var order = await orders.GetByIdAsync(request.Id, ct)
        ?? throw new NotFoundException("Order not found");

    if (order.Status == OrderStatus.Shipped)
        throw new BusinessException("Shipped orders cannot be canceled");
}
```

**Certo:**

```csharp
public async Task<Result> Handle(CancelOrderCommand request, CancellationToken ct)
{
    var order = await orders.GetByIdAsync(request.Id, ct);
    if (order is null)
        return OrderErrors.NotFound;

    var cancellation = order.Cancel(clock.UtcNow);
    if (cancellation.IsFailure)
        return cancellation.Error;

    await unitOfWork.CommitAsync(ct);
    return Result.Success();
}
```

Use o tipo `Result` que o projeto já tem (próprio, ErrorOr, FluentResults). Se não houver, crie um mínimo em `Domain/Abstractions`:

```csharp
public enum ErrorType { Validation, NotFound, Conflict, Forbidden, Failure }

public sealed record Error(string Code, string Description, ErrorType Type)
{
    public static Error NotFound(string code, string description) => new(code, description, ErrorType.NotFound);
    public static Error Conflict(string code, string description) => new(code, description, ErrorType.Conflict);
    public static Error Validation(string code, string description) => new(code, description, ErrorType.Validation);
    public static Error Failure(string code, string description) => new(code, description, ErrorType.Failure);
}

public class Result
{
    protected Result(Error? error) => Error = error;

    public Error? Error { get; }
    public bool IsSuccess => Error is null;
    public bool IsFailure => !IsSuccess;

    public static Result Success() => new(null);
    public static implicit operator Result(Error error) => new(error);
}

public sealed class Result<T> : Result
{
    private readonly T? _value;

    private Result(T value) : base(null) => _value = value;
    private Result(Error error) : base(error) { }

    public T Value => IsSuccess ? _value! : throw new InvalidOperationException("Failed result has no value");

    public static Result<T> Success(T value) => new(value);
    public static implicit operator Result<T>(T value) => new(value);
    public static implicit operator Result<T>(Error error) => new(error);
}
```

Conversão implícita não funciona quando `T` é interface; nesse caso use `Result<T>.Success(value)`. Nunca ignore um `Result` retornado: todo `IsFailure` é tratado ou propagado.
