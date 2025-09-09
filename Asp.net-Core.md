## ASP.NET Core 

**Execution Flow Summary**
Program.cs → appsettings.json → Configure Services → Configure Middleware → launchSettings.json (only dev)

**What is Middleware?**

Middleware is software that sits in the request pipeline and handles HTTP requests/responses.

In ASP.NET Core, middleware components are executed in the order they are registered in the Program.cs / Startup.cs.

```
public class CustomLoggingMiddleware
{
    private readonly RequestDelegate _next;

    public CustomLoggingMiddleware(RequestDelegate next)
    {
        _next = next;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        // Before passing request to next middleware
        Console.WriteLine($"[Request] {context.Request.Method} {context.Request.Path}");

        // Call next middleware in pipeline
        await _next(context);

        // After the next middleware has executed
        Console.WriteLine($"[Response] {context.Response.StatusCode}");
    }
}

### dd
public static class CustomLoggingMiddlewareExtensions
{
    public static IApplicationBuilder UseCustomLogging(this IApplicationBuilder builder)
    {
        return builder.UseMiddleware<CustomLoggingMiddleware>();
    }
}


```
