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

// Create Extensions method (optional)
public static class CustomLoggingMiddlewareExtensions
{
    public static IApplicationBuilder UseCustomLogging(this IApplicationBuilder builder)
    {
        return builder.UseMiddleware<CustomLoggingMiddleware>();
    }
}

// Register our custom middleware
app.UseCustomLogging();

```

Filters

"Filters in ASP.NET Core provide a way to run code before or after key request pipeline stages. They come in five types — Authorization, Resource, Action, Exception, and Result filters.
Custom filters implement interfaces like IAuthorizationFilter, IActionFilter, IExceptionFilter, IResultFilter.

<!--StartFragment--><h1 data-start="444" data-end="480">Types of Filters in ASP.NET Core</h1>


<html>
<body>

Filter Type | Runs When | Example Use
-- | -- | --
Authorization Filters | First, before anything else | Check authentication/roles
Resource Filters | Before model binding & after action execution | Caching, resource initialization
Action Filters | Before & after action method execution | Input validation, logging
Exception Filters | When an unhandled exception occurs | Global error handling, logging
Result Filters | Before & after action result execution | Modify response (e.g., add headers)


</body>
</html>

```
public class MyExceptionFilter : IExceptionFilter
{
    public void OnException(ExceptionContext context)
    {
        context.Result = new ContentResult
        {
            Content = $"Exception Caught: {context.Exception.Message}"
        };
        context.ExceptionHandled = true;
    }
}


```
Registering a Custom Exception Filter Globally
```
builder.Services.AddControllers(options =>
{
    options.Filters.Add<CustomExceptionFilter>();
});
```
Using Exception Filter at Controller or Action Level

```
[TypeFilter(typeof(CustomExceptionFilter))]
[ApiController]
[Route("api/[controller]")]
public class TestController : ControllerBase
{
    [HttpGet("error")]
    public IActionResult GetError()
    {
        throw new Exception("Controller-level exception");
    }

    [HttpGet("action-error")]
    [TypeFilter(typeof(CustomExceptionFilter))]
    public IActionResult GetActionError()
    {
        throw new Exception("Action-level exception");
    }
}

```
Registering a Custom Exception Filter Globally
```
builder.Services.AddControllers(options =>
{
    options.Filters.Add<CustomExceptionFilter>();
});
```
Using Exception Filter at Controller or Action Level
```
[TypeFilter(typeof(CustomExceptionFilter))]
[ApiController]
[Route("api/[controller]")]
public class TestController : ControllerBase
{
    [HttpGet("error")]
    public IActionResult GetError()
    {
        throw new Exception("Controller-level exception");
    }

    [HttpGet("action-error")]
    [TypeFilter(typeof(CustomExceptionFilter))]
    public IActionResult GetActionError()
    {
        throw new Exception("Action-level exception");
    }
}
```
**Final Answer (Interview Style)**

If a filter is registered globally → no need to decorate controllers/actions with it.
If you only want it for specific controller or action → decorate with [TypeFilter] / [ServiceFilter], no need to add globally in Program.cs.
Global is for consistency, local is for specific customization.

** REST (Representational State Transfer)**

It’s an architectural style for designing distributed systems (like web APIs).

REST defines principles/constraints:

Client-Server

Stateless

Cacheable

Layered System

Uniform Interface (resources via URI, HTTP verbs: GET, POST, PUT, DELETE)

