# GitHub Copilot Instructions - Leaderboard Service

## Project Overview

The **Leaderboard Service** is a real-time microservice built with **.NET 8** that manages leaderboards, rankings, and score aggregations for the Virtual Rodeo platform. It provides both REST APIs and SignalR WebSocket connections for real-time score updates.

This service is part of a **5-repository microservices ecosystem**:

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Virtual Rodeo Microservices                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  ┌──────────┐   ┌───────────┐   ┌──────────┐   ┌────────────────┐ │
│  │Unity VR  │──▶│Backend    │──▶│Leaderboard│──▶│  Redis Cache   │ │
│  │Client    │   │API        │   │Service    │   │  (Multi-Region)│ │
│  └──────────┘   └───────────┘   │(THIS REPO)│   └────────────────┘ │
│       │              │           └──────────┘            │          │
│       │              │                 │                 │          │
│       │              │                 │ SignalR Push    │          │
│       │              │                 ▼                 │          │
│       │              │          ┌────────────┐           │          │
│       │              └─────────▶│Frontend    │◀──────────┘          │
│       │                         │Web Portal  │                      │
│       └────────────────────────▶└────────────┘                      │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

### Repository Responsibilities

| Repository | Responsibility | Technology | URL |
|-----------|---------------|-----------|-----|
| **init** | Documentation, infrastructure definitions, deployment scripts | Bicep, Terraform, Markdown | https://github.com/dusty-plate/init |
| **backend-api** | Core game logic, user authentication, score validation, leaderboard proxy | .NET 8, C#, ASP.NET Core | https://github.com/dusty-plate/backend-api |
| **frontend-web** | Web portal for user accounts, leaderboard viewing | React, Next.js, TypeScript | https://github.com/dusty-plate/frontend-web |
| **unity-client** | VR game client for Meta Quest 2/3, rodeo gameplay | Unity 2022.3 LTS, C# 11 | https://github.com/colossus9/unity-client |
| **leaderboard-service** (THIS REPO) | Real-time leaderboard ranking and SignalR broadcasting | .NET 8, SignalR, C# 12 | https://github.com/colossus9/leaderboard-service |

## Tech Stack

### Core Technologies

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| **Runtime** | .NET | 8.0 (LTS) | Modern, high-performance server runtime |
| **Language** | C# | 12 | Language features (primary constructors, collection expressions) |
| **Web Framework** | ASP.NET Core | 8.0 | RESTful API framework with middleware pipeline |
| **Real-time** | SignalR Core | 8.0 | WebSocket-based bidirectional communication |
| **Caching** | StackExchange.Redis | 2.7+ | Redis client with async support |
| **Serialization** | System.Text.Json | 8.0 | High-performance JSON serialization |
| **Testing** | xUnit | 2.6+ | Unit and integration testing framework |
| **Mocking** | Moq | 4.20+ | Mock objects for testing |
| **Logging** | Serilog | 3.1+ | Structured logging with sinks |
| **Authentication** | JWT Bearer | 8.0 | Token-based authentication |

### Azure Services

| Service | Purpose | Cost |
|---------|---------|------|
| **Azure Container Apps** | Serverless container hosting | $10-20/mo (production) |
| **Azure Cache for Redis** | Multi-region distributed cache (shared with backend-api) | Included in ecosystem cost |
| **Application Insights** | APM, distributed tracing, metrics | $2-5/mo |
| **Azure Front Door** | Load balancing, CDN (shared) | Included in ecosystem cost |

## Code Organization

### Project Structure

```
src/LeaderboardService/
├── Controllers/
│   └── LeaderboardController.cs         # REST API endpoints
├── Hubs/
│   └── LeaderboardHub.cs                # SignalR hub for real-time updates
├── Services/
│   ├── ILeaderboardService.cs           # Business logic interface
│   ├── LeaderboardService.cs            # Core leaderboard logic
│   ├── ICacheService.cs                 # Cache abstraction
│   ├── RedisCacheService.cs             # Redis implementation
│   └── IBackendApiClient.cs             # Backend API HTTP client
├── Models/
│   ├── LeaderboardEntry.cs              # Single leaderboard entry
│   ├── LeaderboardQuery.cs              # Query parameters
│   ├── LeaderboardResponse.cs           # API response wrapper
│   ├── Score.cs                         # Score submission model
│   └── SignalR/
│       ├── LeaderboardUpdate.cs         # SignalR update payload
│       └── ScoreUpdate.cs               # Individual score update
├── Middleware/
│   ├── RateLimitingMiddleware.cs        # Rate limiting per IP/user
│   ├── ErrorHandlingMiddleware.cs       # Global exception handling
│   └── RequestLoggingMiddleware.cs      # Structured request logs
├── Configuration/
│   ├── RedisConfiguration.cs            # Redis connection options
│   └── JwtConfiguration.cs              # JWT validation settings
├── Extensions/
│   ├── ServiceCollectionExtensions.cs   # DI registration
│   └── WebApplicationExtensions.cs      # Middleware pipeline
├── Program.cs                            # Application entry point
├── appsettings.json                     # Base configuration
├── appsettings.Development.json         # Dev overrides
└── LeaderboardService.csproj            # Project file
```

### Key Responsibilities

- **Controllers**: Expose REST APIs for querying leaderboards
- **Hubs**: Manage SignalR connections and broadcast real-time updates
- **Services**: Business logic, Redis caching, backend-api integration
- **Models**: Data transfer objects (DTOs) for requests and responses
- **Middleware**: Cross-cutting concerns (auth, logging, rate limiting)

## Coding Standards

### C# Style Guide

Follow **Microsoft C# Coding Conventions**:
- **PascalCase**: Class names, method names, properties, public fields
- **camelCase**: Local variables, method parameters
- **_camelCase**: Private fields (prefix with underscore)
- **UPPER_SNAKE_CASE**: Constants
- **Use `var`**: When type is obvious from right side
- **Async suffix**: Methods returning `Task` or `Task<T>` (e.g., `GetLeaderboardAsync`)
- **Interface prefix**: All interfaces start with `I` (e.g., `ILeaderboardService`)

**Example**:
```csharp
public class LeaderboardService : ILeaderboardService
{
    private readonly ICacheService _cacheService;
    private readonly ILogger<LeaderboardService> _logger;
    private const int MAX_LEADERBOARD_SIZE = 100;

    public LeaderboardService(
        ICacheService cacheService,
        ILogger<LeaderboardService> logger)
    {
        _cacheService = cacheService;
        _logger = logger;
    }

    public async Task<LeaderboardResponse> GetGlobalLeaderboardAsync(
        int limit = MAX_LEADERBOARD_SIZE,
        CancellationToken cancellationToken = default)
    {
        var cacheKey = $"leaderboard:global";
        var cached = await _cacheService.GetAsync<LeaderboardResponse>(cacheKey);
        
        if (cached is not null)
        {
            _logger.LogInformation("Cache hit for {CacheKey}", cacheKey);
            return cached;
        }

        // Fetch from backend-api and cache
        var leaderboard = await FetchAndCacheLeaderboardAsync(cacheKey, limit, cancellationToken);
        return leaderboard;
    }
}
```

### ASP.NET Core Patterns

**Dependency Injection**:
- Register services in `Program.cs` using `builder.Services.AddScoped/Singleton/Transient`
- Use constructor injection for dependencies
- Prefer interfaces over concrete types

**Async/Await**:
- Always use `async/await` for I/O-bound operations
- Pass `CancellationToken` to all async methods
- Use `ConfigureAwait(false)` only in library code (not needed in ASP.NET Core)

**Error Handling**:
- Use global exception middleware for unhandled exceptions
- Return `IActionResult` (e.g., `Ok`, `BadRequest`, `NotFound`) from controllers
- Log exceptions with structured logging

## API Endpoints

### Base URL

- **Development**: `https://localhost:7002`
- **Production**: `https://leaderboard-service.azurecontainerapps.io`

### REST API Endpoints

#### Get Global Leaderboard
```csharp
[HttpGet("global")]
[ProducesResponseType(typeof(LeaderboardResponse), StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status500InternalServerError)]
public async Task<IActionResult> GetGlobal(
    [FromQuery] int limit = 100,
    [FromQuery] int offset = 0,
    CancellationToken cancellationToken = default)
{
    var result = await _leaderboardService.GetGlobalLeaderboardAsync(
        limit, 
        offset, 
        cancellationToken);
    
    return Ok(result);
}
```

**Example Request**:
```http
GET /api/leaderboard/global?limit=50&offset=0
Authorization: Bearer <jwt-token>
```

**Example Response**:
```json
{
  "entries": [
    {
      "rank": 1,
      "userId": "abc123",
      "username": "CowboyKing",
      "score": 9875.5,
      "eventType": "BullRiding",
      "region": "US_EAST",
      "achievedAt": "2025-11-15T18:45:00Z"
    }
  ],
  "totalCount": 1000,
  "lastUpdated": "2025-11-16T12:00:00Z"
}
```

#### Get Regional Leaderboard
```csharp
[HttpGet("regional/{region}")]
public async Task<IActionResult> GetRegional(
    [FromRoute] string region,
    [FromQuery] int limit = 50,
    CancellationToken cancellationToken = default)
{
    if (!IsValidRegion(region))
        return BadRequest($"Invalid region: {region}");

    var result = await _leaderboardService.GetRegionalLeaderboardAsync(
        region, 
        limit, 
        cancellationToken);
    
    return Ok(result);
}
```

**Supported Regions**: `US_EAST`, `US_WEST`, `EU`, `ASIA`

#### Get Friends Leaderboard
```csharp
[HttpGet("friends")]
[Authorize] // Requires authenticated user
public async Task<IActionResult> GetFriends(
    [FromQuery] string userId,
    [FromQuery] int limit = 20,
    CancellationToken cancellationToken = default)
{
    // Verify user is requesting their own friends leaderboard
    var currentUserId = User.FindFirstValue(ClaimTypes.NameIdentifier);
    if (userId != currentUserId)
        return Forbid();

    var result = await _leaderboardService.GetFriendsLeaderboardAsync(
        userId, 
        limit, 
        cancellationToken);
    
    return Ok(result);
}
```

#### Notify Score Update (Internal API - Called by backend-api)
```csharp
[HttpPost("notify")]
[Authorize(Policy = "BackendApiOnly")] // Only backend-api can call this
public async Task<IActionResult> NotifyScoreUpdate(
    [FromBody] ScoreUpdate scoreUpdate,
    CancellationToken cancellationToken = default)
{
    // Invalidate affected caches
    await _cacheService.InvalidateLeaderboardCachesAsync(scoreUpdate);

    // Broadcast to SignalR clients
    await _hubContext.Clients.All.SendAsync(
        "ScoreUpdated", 
        scoreUpdate, 
        cancellationToken);

    return Ok();
}
```

## SignalR Hub Implementation

### Hub Definition

```csharp
[Authorize] // Require authenticated users
public class LeaderboardHub : Hub
{
    private readonly ILeaderboardService _leaderboardService;
    private readonly ILogger<LeaderboardHub> _logger;

    public LeaderboardHub(
        ILeaderboardService leaderboardService,
        ILogger<LeaderboardHub> logger)
    {
        _leaderboardService = leaderboardService;
        _logger = logger;
    }

    public override async Task OnConnectedAsync()
    {
        var userId = Context.UserIdentifier;
        _logger.LogInformation("User {UserId} connected to LeaderboardHub", userId);
        
        // Send current leaderboard snapshot on connect
        var leaderboard = await _leaderboardService.GetGlobalLeaderboardAsync(limit: 10);
        await Clients.Caller.SendAsync("LeaderboardSnapshot", leaderboard);
        
        await base.OnConnectedAsync();
    }

    public override Task OnDisconnectedAsync(Exception? exception)
    {
        var userId = Context.UserIdentifier;
        _logger.LogInformation("User {UserId} disconnected from LeaderboardHub", userId);
        return base.OnDisconnectedAsync(exception);
    }

    // Client can join specific leaderboard groups for filtered updates
    public async Task JoinLeaderboard(string leaderboardType)
    {
        await Groups.AddToGroupAsync(Context.ConnectionId, leaderboardType);
        _logger.LogInformation("User joined leaderboard group: {LeaderboardType}", leaderboardType);
    }

    public async Task LeaveLeaderboard(string leaderboardType)
    {
        await Groups.RemoveFromGroupAsync(Context.ConnectionId, leaderboardType);
        _logger.LogInformation("User left leaderboard group: {LeaderboardType}", leaderboardType);
    }
}
```

### Broadcasting Updates

```csharp
// In LeaderboardService.cs - called after score update
public async Task BroadcastLeaderboardUpdateAsync(LeaderboardUpdate update)
{
    // Broadcast to all clients subscribed to "global" group
    await _hubContext.Clients.Group("global")
        .SendAsync("LeaderboardChanged", update);

    // Broadcast to regional group
    await _hubContext.Clients.Group($"regional_{update.Region}")
        .SendAsync("LeaderboardChanged", update);

    // Broadcast to event-specific group
    await _hubContext.Clients.Group($"event_{update.EventType}")
        .SendAsync("LeaderboardChanged", update);
}
```

### Client-Side Integration (C# / Unity)

```csharp
using Microsoft.AspNetCore.SignalR.Client;

public class LeaderboardManager : MonoBehaviour
{
    private HubConnection _hubConnection;

    private async void Start()
    {
        _hubConnection = new HubConnectionBuilder()
            .WithUrl("https://leaderboard-service.azurecontainerapps.io/leaderboardhub", options =>
            {
                options.AccessTokenProvider = () => Task.FromResult(GetJwtToken());
            })
            .WithAutomaticReconnect()
            .Build();

        // Subscribe to leaderboard updates
        _hubConnection.On<LeaderboardUpdate>("LeaderboardChanged", OnLeaderboardChanged);
        _hubConnection.On<ScoreUpdate>("ScoreUpdated", OnScoreUpdated);
        
        await _hubConnection.StartAsync();
        await _hubConnection.InvokeAsync("JoinLeaderboard", "global");
    }

    private void OnLeaderboardChanged(LeaderboardUpdate update)
    {
        UnityMainThreadDispatcher.Instance().Enqueue(() =>
        {
            Debug.Log($"Leaderboard updated: {update.Entries.Count} entries");
            UpdateLeaderboardUI(update.Entries);
        });
    }

    private async void OnDestroy()
    {
        if (_hubConnection != null)
        {
            await _hubConnection.StopAsync();
            await _hubConnection.DisposeAsync();
        }
    }
}
```

### JavaScript / React Integration

```typescript
import * as signalR from '@microsoft/signalr';

export function useLeaderboard() {
  const [leaderboard, setLeaderboard] = useState<LeaderboardEntry[]>([]);
  const connectionRef = useRef<signalR.HubConnection | null>(null);

  useEffect(() => {
    const connection = new signalR.HubConnectionBuilder()
      .withUrl('https://leaderboard-service.azurecontainerapps.io/leaderboardhub', {
        accessTokenFactory: () => getJwtToken(),
      })
      .withAutomaticReconnect()
      .build();

    connection.on('LeaderboardChanged', (update: LeaderboardUpdate) => {
      console.log('Leaderboard updated:', update);
      setLeaderboard(update.entries);
    });

    connection.start()
      .then(() => connection.invoke('JoinLeaderboard', 'global'))
      .catch((err) => console.error('SignalR connection error:', err));

    connectionRef.current = connection;

    return () => {
      connection.stop();
    };
  }, []);

  return { leaderboard };
}
```

## Redis Caching Strategy

### Cache Configuration

```csharp
// In Program.cs
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = builder.Configuration.GetConnectionString("Redis");
    options.InstanceName = "leaderboard:";
});

builder.Services.AddSingleton<ICacheService, RedisCacheService>();
```

### Cache Service Implementation

```csharp
public class RedisCacheService : ICacheService
{
    private readonly IDistributedCache _cache;
    private readonly ILogger<RedisCacheService> _logger;

    public RedisCacheService(
        IDistributedCache cache,
        ILogger<RedisCacheService> logger)
    {
        _cache = cache;
        _logger = logger;
    }

    public async Task<T?> GetAsync<T>(string key, CancellationToken cancellationToken = default)
    {
        var json = await _cache.GetStringAsync(key, cancellationToken);
        if (json is null)
        {
            _logger.LogDebug("Cache miss for key: {Key}", key);
            return default;
        }

        _logger.LogDebug("Cache hit for key: {Key}", key);
        return JsonSerializer.Deserialize<T>(json);
    }

    public async Task SetAsync<T>(
        string key, 
        T value, 
        TimeSpan expiration, 
        CancellationToken cancellationToken = default)
    {
        var json = JsonSerializer.Serialize(value);
        var options = new DistributedCacheEntryOptions
        {
            AbsoluteExpirationRelativeToNow = expiration
        };

        await _cache.SetStringAsync(key, json, options, cancellationToken);
        _logger.LogDebug("Cached value for key: {Key} with TTL: {Expiration}", key, expiration);
    }

    public async Task RemoveAsync(string key, CancellationToken cancellationToken = default)
    {
        await _cache.RemoveAsync(key, cancellationToken);
        _logger.LogDebug("Removed cache key: {Key}", key);
    }

    public async Task InvalidateLeaderboardCachesAsync(
        ScoreUpdate scoreUpdate, 
        CancellationToken cancellationToken = default)
    {
        // Invalidate all affected leaderboard caches
        var keysToInvalidate = new[]
        {
            "leaderboard:global",
            $"leaderboard:regional:{scoreUpdate.Region}",
            $"leaderboard:event:{scoreUpdate.EventType}",
            $"leaderboard:friends:{scoreUpdate.UserId}"
        };

        foreach (var key in keysToInvalidate)
        {
            await RemoveAsync(key, cancellationToken);
        }

        _logger.LogInformation("Invalidated {Count} leaderboard caches after score update", 
            keysToInvalidate.Length);
    }
}
```

### Cache Keys & TTL

| Cache Key Pattern | Purpose | TTL | Example |
|------------------|---------|-----|---------|
| `leaderboard:global` | Global top 100 | 60 seconds | `leaderboard:global` |
| `leaderboard:regional:{region}` | Regional top 50 | 60 seconds | `leaderboard:regional:US_EAST` |
| `leaderboard:event:{eventType}` | Event-specific top 100 | 120 seconds | `leaderboard:event:BullRiding` |
| `leaderboard:friends:{userId}` | User's friends leaderboard | 300 seconds | `leaderboard:friends:abc123` |

### Cache-Aside Pattern

```csharp
public async Task<LeaderboardResponse> GetGlobalLeaderboardAsync(
    int limit, 
    int offset = 0, 
    CancellationToken cancellationToken = default)
{
    var cacheKey = "leaderboard:global";
    
    // 1. Try to get from cache
    var cached = await _cacheService.GetAsync<LeaderboardResponse>(cacheKey, cancellationToken);
    if (cached is not null)
        return cached;

    // 2. Cache miss - fetch from backend-api
    var leaderboard = await _backendApiClient.GetGlobalLeaderboardAsync(limit, offset, cancellationToken);

    // 3. Store in cache with TTL
    await _cacheService.SetAsync(cacheKey, leaderboard, TimeSpan.FromSeconds(60), cancellationToken);

    return leaderboard;
}
```

## Authentication & Authorization

### JWT Validation

```csharp
// In Program.cs
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.Authority = builder.Configuration["BackendApi:BaseUrl"];
        options.Audience = "leaderboard-service";
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ClockSkew = TimeSpan.FromMinutes(5)
        };

        // SignalR authentication
        options.Events = new JwtBearerEvents
        {
            OnMessageReceived = context =>
            {
                var accessToken = context.Request.Query["access_token"];
                var path = context.HttpContext.Request.Path;

                if (!string.IsNullOrEmpty(accessToken) && path.StartsWithSegments("/leaderboardhub"))
                {
                    context.Token = accessToken;
                }

                return Task.CompletedTask;
            }
        };
    });
```

### Authorization Policies

```csharp
builder.Services.AddAuthorization(options =>
{
    // Policy: Only backend-api can call internal endpoints
    options.AddPolicy("BackendApiOnly", policy =>
        policy.RequireClaim("client_id", "backend-api"));

    // Policy: Admins can view all leaderboards
    options.AddPolicy("Admin", policy =>
        policy.RequireRole("Admin"));
});
```

### Protected Endpoint Example

```csharp
[HttpGet("friends")]
[Authorize] // Require authenticated user
public async Task<IActionResult> GetFriends(
    [FromQuery] string userId,
    CancellationToken cancellationToken = default)
{
    // Verify user is requesting their own data
    var currentUserId = User.FindFirstValue(ClaimTypes.NameIdentifier);
    if (userId != currentUserId)
    {
        _logger.LogWarning("User {CurrentUserId} attempted to access friends leaderboard for {UserId}", 
            currentUserId, userId);
        return Forbid();
    }

    var result = await _leaderboardService.GetFriendsLeaderboardAsync(userId, 20, cancellationToken);
    return Ok(result);
}
```

## Testing Strategy

### Unit Tests (xUnit + Moq)

```csharp
public class LeaderboardServiceTests
{
    private readonly Mock<ICacheService> _mockCache;
    private readonly Mock<IBackendApiClient> _mockBackendApi;
    private readonly Mock<ILogger<LeaderboardService>> _mockLogger;
    private readonly LeaderboardService _service;

    public LeaderboardServiceTests()
    {
        _mockCache = new Mock<ICacheService>();
        _mockBackendApi = new Mock<IBackendApiClient>();
        _mockLogger = new Mock<ILogger<LeaderboardService>>();
        _service = new LeaderboardService(_mockCache.Object, _mockBackendApi.Object, _mockLogger.Object);
    }

    [Fact]
    public async Task GetGlobalLeaderboard_WhenCacheHit_ReturnsFromCache()
    {
        // Arrange
        var expected = new LeaderboardResponse
        {
            Entries = new List<LeaderboardEntry>
            {
                new() { Rank = 1, Username = "Player1", Score = 1000 }
            }
        };
        _mockCache.Setup(c => c.GetAsync<LeaderboardResponse>("leaderboard:global", default))
            .ReturnsAsync(expected);

        // Act
        var result = await _service.GetGlobalLeaderboardAsync(100);

        // Assert
        Assert.Equal(expected, result);
        _mockBackendApi.Verify(b => b.GetGlobalLeaderboardAsync(It.IsAny<int>(), It.IsAny<int>(), default), Times.Never);
    }

    [Fact]
    public async Task GetGlobalLeaderboard_WhenCacheMiss_FetchesFromBackendAndCaches()
    {
        // Arrange
        _mockCache.Setup(c => c.GetAsync<LeaderboardResponse>("leaderboard:global", default))
            .ReturnsAsync((LeaderboardResponse?)null);

        var expected = new LeaderboardResponse { Entries = new List<LeaderboardEntry>() };
        _mockBackendApi.Setup(b => b.GetGlobalLeaderboardAsync(100, 0, default))
            .ReturnsAsync(expected);

        // Act
        var result = await _service.GetGlobalLeaderboardAsync(100);

        // Assert
        Assert.Equal(expected, result);
        _mockCache.Verify(c => c.SetAsync("leaderboard:global", expected, TimeSpan.FromSeconds(60), default), Times.Once);
    }
}
```

### Integration Tests (TestContainers)

```csharp
public class LeaderboardControllerIntegrationTests : IAsyncLifetime
{
    private readonly WebApplicationFactory<Program> _factory;
    private readonly HttpClient _client;
    private readonly RedisContainer _redisContainer;

    public LeaderboardControllerIntegrationTests()
    {
        _redisContainer = new RedisBuilder().Build();

        _factory = new WebApplicationFactory<Program>()
            .WithWebHostBuilder(builder =>
            {
                builder.ConfigureTestServices(services =>
                {
                    // Replace Redis connection with test container
                    var descriptor = services.SingleOrDefault(d => d.ServiceType == typeof(IConnectionMultiplexer));
                    if (descriptor != null)
                        services.Remove(descriptor);

                    services.AddSingleton<IConnectionMultiplexer>(
                        ConnectionMultiplexer.Connect(_redisContainer.GetConnectionString()));
                });
            });

        _client = _factory.CreateClient();
    }

    public async Task InitializeAsync()
    {
        await _redisContainer.StartAsync();
    }

    public async Task DisposeAsync()
    {
        await _redisContainer.DisposeAsync();
        _factory.Dispose();
        _client.Dispose();
    }

    [Fact]
    public async Task GetGlobalLeaderboard_ReturnsOk()
    {
        // Act
        var response = await _client.GetAsync("/api/leaderboard/global?limit=10");

        // Assert
        response.EnsureSuccessStatusCode();
        var content = await response.Content.ReadAsStringAsync();
        var leaderboard = JsonSerializer.Deserialize<LeaderboardResponse>(content);
        
        Assert.NotNull(leaderboard);
        Assert.NotNull(leaderboard.Entries);
    }
}
```

## Deployment

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 8080

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["src/LeaderboardService/LeaderboardService.csproj", "src/LeaderboardService/"]
RUN dotnet restore "src/LeaderboardService/LeaderboardService.csproj"
COPY . .
WORKDIR "/src/src/LeaderboardService"
RUN dotnet build "LeaderboardService.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "LeaderboardService.csproj" -c Release -o /app/publish /p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "LeaderboardService.dll"]
```

### Azure Container Apps Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `ASPNETCORE_ENVIRONMENT` | Environment name | `Production` |
| `Redis__ConnectionString` | Redis connection string (with SSL) | `redisname.redis.cache.windows.net:6380,password=***,ssl=True` |
| `BackendApi__BaseUrl` | Backend API base URL | `https://backend-api.azurecontainerapps.io` |
| `ApplicationInsights__ConnectionString` | App Insights connection string | `InstrumentationKey=***` |
| `Jwt__Authority` | JWT issuer URL | `https://backend-api.azurecontainerapps.io` |

### GitHub Actions Deployment

```yaml
name: Deploy to Azure Container Apps

on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: .
          file: ./Dockerfile
          push: true
          tags: ghcr.io/colossus9/leaderboard-service:latest
      
      - name: Azure Login
        uses: azure/login@v1
        with:
          creds: ${{ secrets.AZURE_CREDENTIALS }}
      
      - name: Deploy to Container Apps
        run: |
          az containerapp update \
            --name leaderboard-service \
            --resource-group dusty-plate-rg \
            --image ghcr.io/colossus9/leaderboard-service:latest \
            --set-env-vars \
              Redis__ConnectionString="${{ secrets.REDIS_CONNECTION_STRING }}" \
              BackendApi__BaseUrl="${{ secrets.BACKEND_API_URL }}"
```

## Cost Considerations

### Development Environment ($0-10/month)

| Resource | Configuration | Monthly Cost |
|----------|--------------|--------------|
| Container Apps | 0.25 vCPU, 0.5 GB RAM, 0-2 replicas, scale-to-zero | $0-10 |
| Redis Cache | Shared with backend-api (East US 2) | $0 (shared) |
| Application Insights | 5 GB free tier | $0 |
| **TOTAL** | | **$0-10** |

### Production Environment ($12-25/month)

| Resource | Configuration | Monthly Cost |
|----------|--------------|--------------|
| Container Apps | 0.5 vCPU, 1 GB RAM, 2-5 replicas, always-on | $10-20 |
| Redis Cache | Shared with backend-api (Premium C1, multi-region) | $0 (shared) |
| Application Insights | ~10 GB data | $2-5 |
| **TOTAL** | | **$12-25** |

**Note**: Redis cost ($15/region, $30 total for East US 2 + West US 2) is shared between backend-api and leaderboard-service, so not counted twice.

## Performance Best Practices

### SignalR Scaling

- **Connection Limits**: Default ASP.NET Core can handle ~10,000 concurrent SignalR connections per instance
- **Azure SignalR Service**: For > 10,000 connections, migrate to Azure SignalR Service ($50-200/mo)
- **Message Batching**: Batch leaderboard updates every 5 seconds to reduce broadcast frequency
- **Backpressure**: Handle slow clients with `AllowReconnect` and connection timeout settings

### Redis Optimization

- **Pipelining**: Batch Redis commands with `IBatch` to reduce round trips
- **Connection Pooling**: StackExchange.Redis maintains connection pool automatically
- **Lua Scripts**: Use Lua scripts for atomic multi-key operations
- **Compression**: Compress large leaderboard responses before caching

**Example - Redis Pipelining**:
```csharp
public async Task InvalidateMultipleKeysAsync(IEnumerable<string> keys)
{
    var batch = _redis.CreateBatch();
    var tasks = keys.Select(key => batch.KeyDeleteAsync(key)).ToList();
    batch.Execute();
    await Task.WhenAll(tasks);
}
```

### API Response Optimization

- **Pagination**: Always limit results (max 100 entries per page)
- **Compression**: Enable response compression middleware
- **ETag/Caching**: Use HTTP caching headers for static leaderboards

## Monitoring & Observability

### Application Insights Metrics

Key metrics to track:
- **Request Duration**: P50, P95, P99 latencies for `/api/leaderboard/*`
- **SignalR Connections**: Active connections, connection failures
- **Cache Hit Rate**: Redis cache effectiveness
- **Error Rate**: 4xx and 5xx responses per minute
- **Dependency Calls**: Backend-api and Redis latencies

### Structured Logging (Serilog)

```csharp
// In Program.cs
builder.Host.UseSerilog((context, configuration) =>
    configuration
        .ReadFrom.Configuration(context.Configuration)
        .Enrich.FromLogContext()
        .WriteTo.Console()
        .WriteTo.ApplicationInsights(context.Configuration["ApplicationInsights:ConnectionString"], TelemetryConverter.Traces));

// In code
_logger.LogInformation(
    "Leaderboard query: {LeaderboardType} {Region} {Limit} took {ElapsedMs}ms",
    leaderboardType, region, limit, stopwatch.ElapsedMilliseconds);
```

### Alerts

Configure alerts for:
- **High Error Rate**: > 5% errors in 5 minutes → Page on-call engineer
- **Slow API Responses**: P95 > 500ms → Investigate performance
- **SignalR Disconnections**: > 10% clients disconnected → Check network issues
- **Redis Connection Failures**: Any failures → Critical alert

## Security Best Practices

### Input Validation

```csharp
[HttpGet("regional/{region}")]
public async Task<IActionResult> GetRegional([FromRoute] string region)
{
    var validRegions = new[] { "US_EAST", "US_WEST", "EU", "ASIA" };
    if (!validRegions.Contains(region))
    {
        return BadRequest($"Invalid region. Valid regions: {string.Join(", ", validRegions)}");
    }

    // ...
}
```

### Rate Limiting

```csharp
public class RateLimitingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly IDistributedCache _cache;
    private const int MAX_REQUESTS_PER_MINUTE = 100;

    public async Task InvokeAsync(HttpContext context)
    {
        var ipAddress = context.Connection.RemoteIpAddress?.ToString();
        var cacheKey = $"ratelimit:{ipAddress}";

        var requestCount = await _cache.GetStringAsync(cacheKey);
        if (int.TryParse(requestCount, out var count) && count >= MAX_REQUESTS_PER_MINUTE)
        {
            context.Response.StatusCode = 429; // Too Many Requests
            context.Response.Headers.Add("Retry-After", "60");
            await context.Response.WriteAsync("Rate limit exceeded. Try again later.");
            return;
        }

        await _cache.SetStringAsync(cacheKey, (count + 1).ToString(), new DistributedCacheEntryOptions
        {
            AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(1)
        });

        await _next(context);
    }
}
```

### Secrets Management

- **No Hardcoded Secrets**: Use Azure Key Vault or environment variables
- **Redis Password**: Store in Azure Key Vault, reference from Container Apps
- **JWT Signing Key**: Shared with backend-api via Key Vault

## Documentation References

### Microsoft Documentation
- [ASP.NET Core Web API](https://learn.microsoft.com/en-us/aspnet/core/web-api/)
- [SignalR Introduction](https://learn.microsoft.com/en-us/aspnet/core/signalr/introduction)
- [Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/)
- [Azure Cache for Redis](https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/)
- [.NET 8 What's New](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-8)

### Internal Documentation
- [init repo - Architecture](https://github.com/dusty-plate/init)
- [backend-api repo - Core API](https://github.com/dusty-plate/backend-api)
- [unity-client repo - VR Game Client](https://github.com/colossus9/unity-client)
- [frontend-web repo - Web Portal](https://github.com/dusty-plate/frontend-web)

## GitHub Copilot Usage

### Effective Prompts

**Good prompts** for generating C# code:
- ✅ "Create an async method in LeaderboardService to get top 50 scores for BullRiding event from Redis cache, with 2-minute TTL"
- ✅ "Implement SignalR hub method to broadcast leaderboard updates to clients in 'global' group with structured logging"
- ✅ "Write xUnit test for GetRegionalLeaderboard that mocks ICacheService and verifies cache hit scenario"
- ✅ "Add rate limiting middleware that limits requests to 100/minute per IP using IDistributedCache"

**Vague prompts** (avoid):
- ❌ "Make the leaderboard work"
- ❌ "Fix the Redis cache"
- ❌ "Add SignalR"

### Code Generation Tips

1. **Be specific** about .NET version, patterns, and libraries:
   - Mention ".NET 8", "ASP.NET Core 8", "SignalR Core", "StackExchange.Redis"
   - Specify patterns: "async/await", "dependency injection", "cache-aside pattern"

2. **Include architecture context**:
   - Reference backend-api integration: "Call backend-api to fetch scores, then cache in Redis"
   - Reference SignalR broadcasting: "Broadcast to all clients in 'global' group after cache invalidation"

3. **Specify testing framework**:
   - "Write xUnit test with Moq" for unit tests
   - "Write integration test using WebApplicationFactory and TestContainers" for integration tests

4. **Reference related services**:
   - "Integrate with backend-api to fetch user data via HttpClient"
   - "Subscribe to unity-client score submissions via SignalR"

## Common Patterns

### Async API Handler with Caching

```csharp
[HttpGet("global")]
public async Task<IActionResult> GetGlobal(
    [FromQuery] int limit = 100,
    CancellationToken cancellationToken = default)
{
    try
    {
        var result = await _leaderboardService.GetGlobalLeaderboardAsync(limit, cancellationToken);
        return Ok(result);
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Failed to retrieve global leaderboard");
        return StatusCode(500, "An error occurred while fetching the leaderboard.");
    }
}
```

### SignalR Broadcast Pattern

```csharp
public async Task NotifyLeaderboardUpdateAsync(LeaderboardUpdate update)
{
    await _hubContext.Clients.Group("global")
        .SendAsync("LeaderboardChanged", update);
    
    _logger.LogInformation(
        "Broadcasted leaderboard update to 'global' group: {EntryCount} entries",
        update.Entries.Count);
}
```

### Redis Cache-Aside Pattern

```csharp
public async Task<T> GetOrSetAsync<T>(
    string key, 
    Func<Task<T>> fetchFunc, 
    TimeSpan ttl,
    CancellationToken cancellationToken = default)
{
    // Try cache first
    var cached = await _cache.GetAsync<T>(key, cancellationToken);
    if (cached is not null)
        return cached;

    // Fetch from source
    var value = await fetchFunc();

    // Store in cache
    await _cache.SetAsync(key, value, ttl, cancellationToken);

    return value;
}
```

## Troubleshooting

### Common Issues

**Issue**: SignalR clients disconnecting frequently  
**Solution**: Check network stability, increase `KeepAliveInterval` and `ServerTimeout` in SignalR client configuration

**Issue**: High Redis latency  
**Solution**: Enable pipelining, use Lua scripts for multi-key operations, verify network connectivity to Redis

**Issue**: Rate limit false positives  
**Solution**: Use `X-Forwarded-For` header for IP detection, whitelist internal backend-api calls

**Issue**: JWT validation failures  
**Solution**: Verify `Authority` and `Audience` in `appsettings.json`, check clock skew between services

## Contact & Support

- **Repository**: https://github.com/colossus9/leaderboard-service
- **Backend API**: https://github.com/dusty-plate/backend-api
- **Unity Client**: https://github.com/colossus9/unity-client
- **Project Docs**: https://github.com/dusty-plate/init

---

**Last Updated**: November 16, 2025  
**Status**: Repository initialized - .NET 8 project structure coming soon

---

## Self-Update Instructions for This File

**Purpose**: This section enables GitHub Copilot to maintain and improve this instruction file over time.

### When to Update This File

Update this file when:
- **New patterns discovered**: Common SignalR/Redis bugs, anti-patterns, or best practices emerge
- **Bugs or issues resolved**: Document fixes for real-time leaderboard issues
- **Features added**: New leaderboard types, ranking algorithms, or real-time features
- **Technology updates**: .NET 8 updates, SignalR updates, Redis client updates

### Central Documentation References

Defer to these single sources of truth:
- **Technology Stack**: [init/docs/TECH-STACK.md](https://github.com/dusty-plate/init/blob/main/docs/TECH-STACK.md)
- **Cost Analysis**: [init/docs/COST-BREAKDOWN.md](https://github.com/dusty-plate/init/blob/main/docs/COST-BREAKDOWN.md)

**Last Self-Update**: 2025-11-16 by GitHub Copilot
