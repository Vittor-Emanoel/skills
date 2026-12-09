---
title: Handler testado com xUnit + Moq, verificando o Result
impact: HIGH
tags: testing, xunit, moq
---

## Teste de handler

Todo handler de command tem teste unitário em xUnit, com Moq nas dependências de I/O (repositories, Unit of Work, clock, job client). O teste verifica o `Result` devolvido e o efeito observável (o que foi adicionado, se o commit aconteceu), não a ordem interna das chamadas. Entidades de domínio são reais, nunca mockadas.

**Errado:**

```csharp
[Fact]
public async Task Test1()
{
    var repo = new Mock<IOrderRepository>();
    var order = new Mock<Order>();
    repo.Setup(r => r.GetByIdAsync(It.IsAny<Guid>(), It.IsAny<CancellationToken>())).ReturnsAsync(order.Object);
    var handler = new CancelOrderCommandHandler(repo.Object, Mock.Of<IUnitOfWork>(), Mock.Of<IDateTimeProvider>());

    await handler.Handle(new CancelOrderCommand(Guid.NewGuid()), default);

    repo.Verify(r => r.GetByIdAsync(It.IsAny<Guid>(), It.IsAny<CancellationToken>()), Times.Once);
}
```

**Certo:**

```csharp
public sealed class CancelOrderCommandHandlerTests
{
    private readonly Mock<IOrderRepository> orders = new();
    private readonly Mock<IUnitOfWork> unitOfWork = new();
    private readonly CancelOrderCommandHandler handler;

    public CancelOrderCommandHandlerTests() =>
        handler = new CancelOrderCommandHandler(orders.Object, unitOfWork.Object, new FakeClock());

    [Fact]
    public async Task Handle_WhenOrderDoesNotExist_ReturnsNotFound()
    {
        orders.Setup(o => o.GetByIdAsync(It.IsAny<Guid>(), It.IsAny<CancellationToken>()))
            .ReturnsAsync((Order?)null);

        var result = await handler.Handle(new CancelOrderCommand(Guid.NewGuid()), CancellationToken.None);

        Assert.Equal(OrderErrors.NotFound, result.Error);
        unitOfWork.Verify(u => u.CommitAsync(It.IsAny<CancellationToken>()), Times.Never);
    }

    [Fact]
    public async Task Handle_WhenOrderIsPending_CancelsAndCommits()
    {
        var order = OrderFactory.Pending();
        orders.Setup(o => o.GetByIdAsync(order.Id, It.IsAny<CancellationToken>())).ReturnsAsync(order);

        var result = await handler.Handle(new CancelOrderCommand(order.Id), CancellationToken.None);

        Assert.True(result.IsSuccess);
        Assert.Equal(OrderStatus.Canceled, order.Status);
        unitOfWork.Verify(u => u.CommitAsync(It.IsAny<CancellationToken>()), Times.Once);
    }
}
```

Cubra o caminho feliz e cada erro do catálogo que o handler pode devolver. Entidades e value objects são testados direto, sem mock. Use `[Theory]` com `[InlineData]` para o mesmo comportamento com entradas diferentes. Use a lib de assert que o projeto já tiver; sem nenhuma, `Assert` do xUnit. Escreva os testes e deixe a execução para o usuário.
