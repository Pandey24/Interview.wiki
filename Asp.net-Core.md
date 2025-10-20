## ASP.NET Core 

### ASP.NET Core request life cycle in summary (when a request is made)

Request received → Client request reaches Kestrel web server (or IIS as a reverse proxy).

Middleware pipeline → Request passes through the configured middleware in order (UseRouting, UseAuthentication, UseAuthorization, etc.).

Routing → UseRouting matches the request to the appropriate endpoint (controller, Razor page, API, etc.).

Endpoint execution → Controller action / Razor page is invoked → model binding, validation, and filters run.

Business logic & response generation → Action executes and returns a result (HTML, JSON, etc.).

Response pipeline → Response flows back through middleware (logging, exception handling, response compression, etc.).

Kestrel sends response → Back to the client.

👉 In one line:
Request → Kestrel → Middleware pipeline → Routing → Endpoint (Controller/Action) → Response pipeline → Kestrel → Client

### What is Middleware? 
In ASP.NET Core, middleware is software that sits in the request/response pipeline and processes HTTP requests before passing them to the next component.

Each middleware can handle, modify, or short-circuit requests.
Common built-in middleware: Authentication, Authorization, Static Files, Exception Handling, Logging.

In ASP.NET Core, middleware components are executed in the order they are registered in the Program.cs / Startup.cs.
Real Example from my Project

👉 In one of my projects, we built a Custom Middleware for Request Logging and Header Validation.
👉 i have also created custom middileware for global exception handling (unhandledexception) 
Use Case:

We had multiple APIs accessed by clients.

Each request needed to carry a custom API key in the header.

We also wanted to log execution time and user info for monitoring.
```
public class ApiKeyMiddleware
{
    private readonly RequestDelegate _next;
    private const string ApiKeyHeader = "X-API-KEY";

    public ApiKeyMiddleware(RequestDelegate next)
    {
        _next = next;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        // Validate Header
        if (!context.Request.Headers.TryGetValue(ApiKeyHeader, out var extractedKey) 
            || extractedKey != "MySecretKey123")
        {
            context.Response.StatusCode = 401; // Unauthorized
            await context.Response.WriteAsync("API Key is missing or invalid.");
            return; // short-circuit
        }

        var startTime = DateTime.Now;

        await _next(context); // call next middleware

        var duration = DateTime.Now - startTime;
        Console.WriteLine($"Request took {duration.TotalMilliseconds} ms");
    }
}


// Create Extensions method (optional)
public static class CustomApiKeyMiddleware
{
    public static IApplicationBuilder UseApiKeyMiddleware(this IApplicationBuilder builder)
    {
        return builder.UseMiddleware<ApiKeyMiddleware>();
    }
}

// Register our custom middleware
app.UseApiKeyMiddleware();
//or directly we can call
 builder.UseMiddleware<ApiKeyMiddleware>();

```
### middleware methods

app.Use() → Adds middleware to the pipeline. It can process the request and pass it to the next middleware using next().

app.Run() → Adds a terminal middleware. It does not call the next middleware, so it ends the pipeline.

app.Map() → Used for branching the pipeline based on the request path (e.g., /api, /admin). Each branch can have its own middleware.
### Filters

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

### session management in asp.net core

```
var builder = WebApplication.CreateBuilder(args);

// Add services
builder.Services.AddDistributedMemoryCache();  
builder.Services.AddSession(options =>
{
    options.IdleTimeout = TimeSpan.FromMinutes(20); // session timeout
    options.Cookie.HttpOnly = true;                 // security
    options.Cookie.IsEssential = true;              // required for GDPR
});

var app = builder.Build();

// Enable session before routing
app.UseSession();

//---------------User in controller--------------------

// Store value in session
HttpContext.Session.SetString("UserName", "Suraj");

// Retrieve value
var user = HttpContext.Session.GetString("UserName");

// Store complex data (by serializing to JSON)
HttpContext.Session.SetInt32("UserId", 101);
var id = HttpContext.Session.GetInt32("UserId");


```
### Difference between IServiceCollection & IApplicationBuilder
In .NET 6+
🔹 WebApplicationBuilder — the main entry point
When we start a .NET Core app (especially from .NET 6+), Program.cs usually looks like this:

``` var builder = WebApplication.CreateBuilder(args); ```

This builder object is of type WebApplicationBuilder, and it internally contains two major things:

builder.Services → an IServiceCollection used for dependency injection

builder.Configuration → used to read appsettings.json, environment variables, etc.

builder.Environment → environment info (Development, Production, etc.)

```
public sealed class WebApplicationBuilder
{
    // ✅ The underlying host builder
    public IHostBuilder Host { get; }

    // ✅ The DI service container
    public IServiceCollection Services { get; }

    // ✅ Configuration (appsettings.json, env vars)
    public ConfigurationManager Configuration { get; }

    // ✅ Environment info
    public IWebHostEnvironment Environment { get; }

    // ✅ Method to build the final app
    public WebApplication Build() { ... } // explain in below
}


```
=> Note : WebApplication.CreateBuilder() is a static factory method defined inside the WebApplication class, and this method returns a WebApplicationBuilder object. so We don’t write new WebApplicationBuilder(args) directly
because CreateBuilder() sets up a lot of defaults for us — logging, config, Kestrel web server, environment, etc.

### 🔹 1.  IServiceCollection — used to register services
When you call:

``` var app = builder.Build(); ```

It creates a WebApplication object.
That WebApplication is a wrapper around an IHost (the internal hosting system) and it implements IApplicationBuilder (so you can configure middlewares).

```
public WebApplication Build()
{
    // 1. Build the host
    IHost host = _hostBuilder.Build();

    // 2. Create a WebApplication instance
    var app = new WebApplication(host);

    // 3. Initialize the middleware pipeline
    app.Initialize();

    // 4. Return the app (implements IApplicationBuilder)
    return app;
}
```


When you write:
```
builder.Services.AddControllers();
builder.Services.AddDbContext<AppDbContext>();
builder.Services.AddScoped<IUserService, UserService>();
```
You’re adding dependencies to the built-in Dependency Injection (DI) container.
Here, IServiceCollection is the interface representing that container configuration.

Later, at runtime, .NET resolves these dependencies automatically when your controllers or services ask for them.

### 🔹 2. IApplicationBuilder — used to configure the HTTP pipeline

```
var app = builder.Build();
app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
```
app is of type WebApplication, which implements IApplicationBuilder.
You can configure middleware using this builder:
So IApplicationBuilder is what you use after service registration, to build the request pipeline.
 

***

### REST (Representational State Transfer)**

It’s an architectural style for designing distributed systems (like web APIs).

REST defines principles/constraints:

Client-Server

Stateless

Cacheable

Layered System

Uniform Interface (resources via URI, HTTP verbs: GET, POST, PUT, DELETE)

### 🔹 ASP.NET Core Return Types (Quick Revision)

* Primitive / Simple → Returns plain value

public string GetName() => "Suraj";


* Complex Object → Auto JSON serialization

public User GetUser() => new User { Id = 1, Name = "Suraj" };


* IActionResult → Flexible, multiple results

``` public IActionResult Get(int id) => id > 0 ? Ok("Valid") : BadRequest(); ```


* ActionResult<T> → Strongly typed + status codes

``` public ActionResult<User> GetUser(int id) => new User { Id = id, Name = "Suraj" }; ```


* Task / Task<T> → Async return

``` public async Task<User> GetUserAsync() => await _service.GetUser(); ```


FileResult → Return file download

public FileResult Download() => File("/file.txt", "text/plain");


JsonResult → Return JSON explicitly

public JsonResult GetJson() => Json(new { Id = 1, Name = "Suraj" });


ContentResult → Return plain text/HTML

public ContentResult Show() => Content("Hello World");

### HTTP Status Codes (Quick Reference)

✅ 2xx – Success

200 OK → Request successful.

201 Created → Resource created successfully.

202 Accepted → Request accepted for processing (async).

204 No Content → Success but no response body.

⚠️ 3xx – Redirection

301 Moved Permanently → Resource moved to new URL.

302 Found → Temporary redirect.

304 Not Modified → Cached resource still valid.

❌ 4xx – Client Errors

400 Bad Request → Invalid request data.

401 Unauthorized → Authentication required / invalid token.

403 Forbidden → Access denied (no permission).

404 Not Found → Resource not found.

405 Method Not Allowed → HTTP method not supported.

409 Conflict → Request conflicts with current state (e.g., duplicate data).

429 Too Many Requests → Rate limit exceeded.

💥 5xx – Server Errors

500 Internal Server Error → Generic server failure.

502 Bad Gateway → Invalid response from upstream server.

503 Service Unavailable → Server overloaded or down for maintenance.

504 Gateway Timeout → Upstream server didn’t respond in time.

***


### 🔹 What is Resilience in APIs?

Definition:
Resilience is the ability of an API or system to handle failures gracefully — like timeouts, downstream service crashes, or high load — without breaking the entire system.

Think of it as: “Even if part of the system fails, the API still responds reliably.”

🔹 Common API Failures / Issues

Timeouts → API takes too long to respond.

Network failures → Request can’t reach the service.

Service unavailable → Downstream service crashes.

High load / throttling → Too many concurrent requests.

🔹 Solutions / Patterns to Implement Resilience

Here’s what you can mention in an interview:

1. Retry Policy

Automatically retry failed requests.

Use exponential backoff to avoid overwhelming the service.

Example: Retry up to 3 times with 2s → 4s → 8s delays.

2. Circuit Breaker

Stops sending requests to a failing service for a period.

Prevents cascading failures.

Example: If 5 consecutive requests fail, stop calling the service for 30 seconds.

3. Timeouts

Set a maximum wait time for API calls.

Prevents long-running requests from blocking threads.

Example: HTTP client timeout = 5 seconds.

4. Fallback / Graceful Degradation

Provide a default response if the downstream API fails.

Example: Return cached data or a friendly error message.

5. Bulkheads

Isolate components or services so that failure in one doesn’t affect others.

Example: Separate thread pools for critical vs non-critical API calls.

🔹 Azure / Cloud Solutions

Azure API Management (APIM) → Can enforce policies for retries, rate limits, and circuit breakers.

Azure Functions / App Service → Use policies in HTTP client libraries.

Service Bus / Event Grid → Asynchronous messaging helps resilience by decoupling services.

🔹 Interview-Friendly Explanation

"Resilience in APIs means building the system to handle failures gracefully. We can implement it using retry policies with exponential backoff, circuit breakers to stop calling failing services, timeouts to avoid blocking, fallbacks for default responses, and bulkheads to isolate services. In Azure, APIM policies, Service Bus, and Event Grid can help achieve resilience in cloud applications."

* difference IHost   IHostBuilder   IHostedService 
<html>
<body>
<!--StartFragment--><h2 data-start="2396" data-end="2443"><strong data-start="2399" data-end="2443">Quick Comparison Table (Interview Style)</strong></h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Interface | Purpose | When Used
-- | -- | --
IHost | Fully built and running host | At runtime to start the app
IHostBuilder | Configure and build the host | During app startup / configuration
IHostedService | Background task running inside the host | For timed jobs, queues, background processing

</div></div><!--EndFragment-->
</body>
</html>

***


***
[dotnet_core_interview_revision.pdf](https://github.com/user-attachments/files/22518308/dotnet_core_interview_revision.pdf)
