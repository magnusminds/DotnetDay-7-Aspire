# .NET Aspire sample: Blazor, minimal API, Redis and OpenTelemetry

A .NET 9 solution orchestrated with [.NET Aspire](https://learn.microsoft.com/dotnet/aspire/): a Blazor web front end calls a minimal weather API, with Redis output caching and the Aspire dashboard for logs, traces and metrics.

```mermaid
flowchart LR
    H[Aspire.AppHost] -. starts .-> W
    H -. starts .-> A
    H -. starts .-> R
    W[Aspire.Web - Blazor] --> A[Aspire.ApiService - minimal API]
    W --> R[(Redis output cache)]
```

## Projects

| Project | Purpose |
|---|---|
| `Aspire.AppHost` | Orchestrates Redis, the API and the web app |
| `Aspire.ApiService` | Minimal API with OpenAPI and [Scalar](https://github.com/scalar/scalar) reference |
| `Aspire.Web` | Blazor front end with interactive server rendering |
| `Aspire.ServiceDefaults` | OpenTelemetry, health checks, service discovery and resilience |

## Implementation notes

**Orchestration** (`Aspire.AppHost/Program.cs`): the web app waits for Redis and the API before it starts.

```csharp
var cache = builder.AddRedis("cache");
var apiService = builder.AddProject<Projects.Aspire_ApiService>("apiservice");

builder.AddProject<Projects.Aspire_Web>("webfrontend")
    .WithExternalHttpEndpoints()
    .WithReference(cache).WaitFor(cache)
    .WithReference(apiService).WaitFor(apiService);
```

**Shared defaults** (`Aspire.ServiceDefaults/Extensions.cs`), added with `builder.AddServiceDefaults()`:

| Concern | What is configured |
|---|---|
| Logging, metrics, tracing | OpenTelemetry for ASP.NET Core, HTTP client and .NET runtime; OTLP export when `OTEL_EXPORTER_OTLP_ENDPOINT` is set |
| Resilience | Standard resilience handler on every `HttpClient` |
| Service discovery | Enabled for every `HttpClient` |
| Health checks | `/health` and `/alive`, in Development only |

**Caching:** the Weather page streams its rendering and caches output in Redis for 5 seconds with `[OutputCache(Duration = 5)]`.

## Run

Requirements: [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0) or later and a running container runtime such as Docker Desktop (for Redis).

```bash
dotnet run --project Aspire.AppHost
```

Open the Aspire dashboard link printed in the console. The API reference is at `/scalar/v1` on the API service.

## Worth knowing

- The weather endpoint **fails on purpose about one time in three**, so you can inspect errors and traces in the dashboard.
- The web app reads the API address from `ApiserviceEndpoint` in `Aspire.Web/appsettings.json`.

## About MagnusMinds

Built by [MagnusMinds IT Solution](https://github.com/magnusminds), a software engineering company working with .NET, Azure, AI and cloud technologies.

[.NET Core development services](https://www.magnusminds.net/dot-net-core-development-services-company) · [Azure cloud consulting](https://www.magnusminds.net/azure-cloud-consulting-services) · [Case studies](https://www.magnusminds.net/case-studies) · [Contact us](https://www.magnusminds.net/contact-us)
