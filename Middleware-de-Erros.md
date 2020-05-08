# Middleware de Erros

A implementação de intermediador para o tratamento de erros permite maior controle sobre o disparo de exceções na aplicação, e facilita a associação de determinados erros com um código Http ou mesmo um padrão

## Implementação

Uma classe que trata erros disparados pela aplicação não necessita implementar nenhuma interface em específico.

No exemplo abaixo, o tratamento de exceções verifica qual tipo de exceção customizada foi disparada, e então atribui um código Http específico para o retorno, e retorna a mensagem de erro em um formato padrão, sem a necessidade de interromper a aplicação ao se disparar erros.

```csharp
public class ErrorHandlingMiddleware
{
    private readonly RequestDelegate _next;

    public ErrorHandlingMiddleware(RequestDelegate next) => _next = next;

    public async Task Invoke(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (Exception ex)
        {
            await HandleExceptionAsync(context, ex);
        }
    }

    private static Task HandleExceptionAsync(HttpContext context, Exception ex)
    {
        var code = ex switch
        {
            NotFoundException _ => HttpStatusCode.NotFound,
            BadRequestException _ => HttpStatusCode.BadRequest,
            UnauthorizedException _ => HttpStatusCode.Unauthorized,
            _ => HttpStatusCode.InternalServerError
        };

        var result = JsonConvert.SerializeObject(new { error = ex.Message });
        context.Response.ContentType = "application/json";
        context.Response.StatusCode = (int)code;
        return context.Response.WriteAsync(result);
    }
}
```

Em _Configure_ da classe _Startup_ só é necessário informar o tipo do intermediador, que este passará a ser invocado nas chamadas da aplicação.

```csharp
app.UseMiddleware(typeof(ErrorHandlingMiddleware));
```

## Utilização

Por fim, a utilização do tratamento de erros, é notado ao se disparar exceções, tanto as customizadas que produzem códigos de erro específicos, quanto as padrões do sistema que também vão seguir o modelo padrão de retorno da aplicação

```csharp
if (string.IsNullOrEmpty(tabela.Nome))
    throw new BadRequestException("Nome não informado para a tabela");
```
