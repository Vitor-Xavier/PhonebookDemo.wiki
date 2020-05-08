# NET Core Background Services

## Tarefas em segundo plano em fila

Enfileira tarefas para execução em segundo plano

### Lista de tarefas

Lista de tarefas como Singleton.

```csharp
public interface IBackgroundTaskQueue
{
    void Queue(Func<CancellationToken, Task> workItem);

    Task<Func<CancellationToken, Task>> Dequeue(CancellationToken cancellationToken);
}

public class BackgroundTaskQueue : IBackgroundTaskQueue
{
    private ConcurrentQueue<Func<CancellationToken, Task>> _workItems = new ConcurrentQueue<Func<CancellationToken, Task>>();

    private SemaphoreSlim _signal = new SemaphoreSlim(0);

    public void Queue(Func<CancellationToken, Task> workItem)
    {
        if (workItem == null)
        {
            throw new ArgumentNullException(nameof(workItem));
        }

        _workItems.Enqueue(workItem);
        _signal.Release();
    }

    public async Task<Func<CancellationToken, Task>> Dequeue(CancellationToken cancellationToken)
    {
        await _signal.WaitAsync(cancellationToken);
        _workItems.TryDequeue(out var workItem);

        return workItem;
    }
}
```

### Serviço hospedado

Tarefa em segundo plano, aguardando a nova tarefa para execução.

```csharp
public class QueuedHostedService : BackgroundService
{
    private readonly ILogger<QueuedHostedService> _logger;

    public IBackgroundTaskQueue TaskQueue { get; }

    public QueuedHostedService(IBackgroundTaskQueue taskQueue, ILogger<QueuedHostedService> logger)
    {
        TaskQueue = taskQueue;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _logger.LogInformation($"Queued Hosted Service is running.");

        await BackgroundProcessing(stoppingToken);
    }

    private async Task BackgroundProcessing(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            var workItem = await TaskQueue.Dequeue(stoppingToken);

            try
            {
                await workItem(stoppingToken);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error occurred executing {WorkItem}.", nameof(workItem));
            }
        }
    }

    public override async Task StopAsync(CancellationToken stoppingToken)
    {
        _logger.LogInformation("Queued Hosted Service is stopping.");

        await base.StopAsync(stoppingToken);
    }
}
```

### Configuração em *Program.cs*

```csharp
services.AddHostedService<QueuedHostedService>();
services.AddSingleton<IBackgroundTaskQueue, BackgroundTaskQueue>();
```

### Utilização de lista de tarefas

```csharp
_taskQueue.Queue(async _ => await MethodAsync());
```

Fonte: [Background Service](https://docs.microsoft.com/pt-br/aspnet/core/fundamentals/host/hosted-services?view=aspnetcore-3.1&tabs=visual-studio#queued-background-tasks)

## Tarefas em processos secundários

Executa tarefas em processos secundários da aplicação.

```csharp
Task.Run(() => MethodAsync());
```

## Acessando contexto do Entity Framework

Service Scope Factory pode ser injetado no construtor sem a necessidade de configuração adicional.

```csharp
private readonly IServiceScopeFactory serviceScopeFactory;

public ApiController(IServiceScopeFactory serviceScopeFactory)
{
    serviceScopeFactory = serviceScopeFactory;
}
```

Na chamada do método, passar o Service Scope Factory

```csharp
Task.Run(() => MethodAsync(id, serviceScopeFactory));
```

Dentro do método o Service Scope Factory é utilizado para criar um novo escopo e acionar a Injeção de Pependência para obter os serviços necessários, e no final de sua execução o método *Dispose* deve ser chamado para permitir a limpeza dos serviços utilizados, chamado ao final do *using*.

```csharp
private async Task MethodAsync(string id, IServiceScopeFactory serviceScopeFactory)
{
    await Task.Delay(TimeSpan.FromSeconds(30));

    using var scope = serviceScopeFactory.CreateScope();
    var dbContext = scope.ServiceProvider.GetService<ApplicationDbContext>();

    (...)
}
```

Fonte: [Accessing Context](https://blog.hildenco.com/2018/12/accessing-entity-framework-context-on.html)
