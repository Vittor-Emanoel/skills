---
title: Enfileira por IBackgroundJobClient, recorrentes registrados num lugar só
impact: MEDIUM
tags: hangfire, jobs, testing, recurring
---

## Cliente injetado e recorrentes centralizados

Enfileire pelo `IBackgroundJobClient` injetado (ou por uma interface da `Application`, como `IJobScheduler`, implementada em `Infrastructure`). As classes estáticas `BackgroundJob` e `RecurringJob` não podem ser mockadas em teste e acoplam a `Application` ao Hangfire. Jobs recorrentes são registrados num único ponto na inicialização, com id estável e cron explícito.

**Errado:**

```csharp
public async Task<Result<Guid>> Handle(CreateOrderCommand request, CancellationToken ct)
{
    BackgroundJob.Enqueue(() => Console.WriteLine("created"));
}

RecurringJob.AddOrUpdate(() => new CleanupJob().Run(), "*/5 * * * *");
```

**Certo:**

```csharp
public interface IJobScheduler
{
    void Enqueue<TJob>(Expression<Func<TJob, Task>> job);
}

internal sealed class HangfireJobScheduler(IBackgroundJobClient client) : IJobScheduler
{
    public void Enqueue<TJob>(Expression<Func<TJob, Task>> job) => client.Enqueue(job);
}
```

```csharp
public static class RecurringJobs
{
    public static void Register(IRecurringJobManager jobs)
    {
        jobs.AddOrUpdate<ExpireDraftOrdersJob>(
            "orders:expire-drafts",
            job => job.RunAsync(CancellationToken.None),
            Cron.Hourly);

        jobs.AddOrUpdate<ChargeSubscriptionsJob>(
            "subscriptions:charge",
            job => job.RunAsync(CancellationToken.None),
            "0 6 * * *",
            new RecurringJobOptions { TimeZone = TimeZoneInfo.FindSystemTimeZoneById("America/Sao_Paulo") });
    }
}
```

O dashboard do Hangfire fica protegido por autorização e fora do ambiente público. Filas com nome (`[Queue("emails")]`) separam trabalho lento do crítico.
