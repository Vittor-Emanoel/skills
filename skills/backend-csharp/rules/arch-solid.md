---
title: Aplique SOLID no desenho de classes e interfaces
impact: CRITICAL
tags: solid, design, architecture
---

## SOLID

Cada princípio tem um sinal concreto no código. Antes de terminar, confira as classes novas ou alteradas contra os cinco.

| Princípio | Como fica no projeto | Sinal de violação |
|---|---|---|
| **S**ingle responsibility | Um handler por caso de uso; entidade cuida das próprias regras; repository só persiste | Classe `OrderService` com 15 métodos; handler que valida, calcula, persiste, manda e-mail e gera PDF |
| **O**pen/closed | Comportamento novo entra como implementação nova (strategy, handler, behavior), sem editar o que já funciona | `switch` por tipo repetido em vários lugares, que cresce a cada tipo novo |
| **L**iskov substitution | Toda implementação de uma interface honra o contrato inteiro | Implementação que lança `NotImplementedException` ou ignora parâmetro |
| **I**nterface segregation | Interfaces pequenas, do ponto de vista de quem consome (`IOrderReadService` separado de `IOrderRepository`) | Interface com métodos que metade dos consumidores não usa |
| **D**ependency inversion | Camadas internas declaram interfaces, `Infrastructure` implementa, o container injeta (`arch-dependency-inversion`) | `Application` referenciando Dapper, driver de banco ou SDK externo |

**Errado:**

```csharp
public interface INotificationService
{
    Task SendEmailAsync(string to, string body);
    Task SendSmsAsync(string phone, string body);
    Task SendPushAsync(Guid userId, string body);
}

internal sealed class EmailNotificationService : INotificationService
{
    public Task SendSmsAsync(string phone, string body) => throw new NotImplementedException();
    public Task SendPushAsync(Guid userId, string body) => throw new NotImplementedException();
}
```

**Certo:**

```csharp
public interface INotificationChannel
{
    NotificationChannel Channel { get; }
    Task<Result> SendAsync(Notification notification, CancellationToken ct);
}

internal sealed class EmailChannel(IEmailSender sender) : INotificationChannel { ... }
internal sealed class SmsChannel(ISmsGateway gateway) : INotificationChannel { ... }
```

SOLID é ferramenta para o código mudar com segurança, não meta em si. Não crie camadas extras só para "cumprir" um princípio (`pattern-on-demand`).
