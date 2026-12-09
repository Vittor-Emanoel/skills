---
title: Nome do teste diz cenário e resultado, em inglês, sem comentários
impact: HIGH
tags: testing, naming, comments
---

## Teste autoexplicativo

O nome segue `Method_Scenario_ExpectedResult` em inglês, e o corpo se lê sozinho: arrange, act e assert separados por uma linha em branco, sem comentários `// Arrange`. Dados de teste vêm de factories com nome de intenção, não de objetos montados campo a campo em todo teste.

**Errado:**

```csharp
[Fact]
public void TesteCancelamento()
{
    // Arrange
    var o = new Order(Guid.NewGuid(), Guid.NewGuid(), OrderStatus.Shipped, 100, DateTime.Now);

    // Act
    var r = o.Cancel(DateTime.Now);

    // Assert
    Assert.False(r.IsSuccess);
}
```

**Certo:**

```csharp
[Fact]
public void Cancel_WhenOrderIsShipped_ReturnsAlreadyShipped()
{
    var order = OrderFactory.Shipped();

    var result = order.Cancel(FakeClock.Now);

    Assert.Equal(OrderErrors.AlreadyShipped, result.Error);
}
```

Um comportamento por teste. Datas vêm de um clock fake, nunca de `DateTime.Now`. Factories de teste ficam num projeto ou pasta compartilhada (`tests/Shared/Factories`).
