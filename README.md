# Virtual Rodeo - Leaderboard Service

[![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet)](https://dotnet.microsoft.com/)
[![SignalR](https://img.shields.io/badge/SignalR-Real--time-green)](https://dotnet.microsoft.com/apps/aspnet/signalr)
[![Azure Container Apps](https://img.shields.io/badge/Azure-Container_Apps-0078D4?logo=microsoft-azure)](https://azure.microsoft.com/en-us/products/container-apps)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

Real-time leaderboard microservice providing live score updates and rankings for Virtual Rodeo.

## 🎯 Overview

The Leaderboard Service is a dedicated microservice responsible for managing real-time leaderboards, rankings, and score aggregations. It uses SignalR for push-based updates, Redis for caching, and provides both REST APIs and WebSocket connections for clients.

## 🏗️ Architecture Context

Part of the Virtual Rodeo microservices ecosystem:

```
┌─────────────────────────────────────────────────────────────────┐
│                    Virtual Rodeo Platform                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────────┐     ┌──────────────┐     ┌─────────────────┐ │
│  │Unity Client  │────▶│Backend API   │────▶│Leaderboard Svc  │ │
│  │              │     │              │     │  (THIS REPO)    │ │
│  │              │     │              │     │                 │ │
│  └──────────────┘     └──────────────┘     └─────────────────┘ │
│         │                    │                      │            │
│         │                    │                      │            │
│         │                    │                      ▼            │
│         │                    │             ┌──────────────────┐ │
│         │                    │             │  Redis Cache     │ │
│         │                    │             │  (Active-Active) │ │
│         │                    │             │  East/West US    │ │
│         │                    │             └──────────────────┘ │
│         │                    │                                   │
│         │                    ▼                                   │
│         │            ┌───────────────┐                          │
│         └───────────▶│Frontend Web   │                          │
│                      └───────────────┘                          │
└─────────────────────────────────────────────────────────────────┘
```

### Repository Responsibilities

| Repository | Role | Technology | URL |
|-----------|------|-----------|-----|
| **init** | Documentation, infrastructure, deployment | Bicep/Terraform | https://github.com/dusty-plate/init |
| **backend-api** | Core game logic, user management, proxies to leaderboard | .NET 8 / C# | https://github.com/dusty-plate/backend-api |
| **frontend-web** | Web portal for accounts and leaderboards | React/Next.js | https://github.com/dusty-plate/frontend-web |
| **unity-client** | VR game client | Unity 2022.3 LTS / C# | https://github.com/colossus9/unity-client |
| **leaderboard-service** (THIS REPO) | Real-time rankings and score aggregation | .NET 8 / SignalR | https://github.com/colossus9/leaderboard-service |

## 🚀 Features

### Real-time Updates
- **SignalR Hubs**: Push leaderboard changes to connected clients instantly
- **WebSocket Support**: Persistent connections for live score updates
- **Automatic Reconnection**: Client SDKs handle disconnections gracefully
- **Scalable Broadcasting**: Efficient message distribution to thousands of concurrent clients

### Leaderboard Types
- **Global Leaderboard**: Top 100 players worldwide
- **Regional Leaderboards**: Rankings by geographic region (US East, US West, EU, Asia)
- **Friends Leaderboard**: Compare scores with friends
- **Event-Specific Leaderboards**: Separate rankings per rodeo event (Bull Riding, Barrel Racing, etc.)
- **Time-Based Leaderboards**: Daily, weekly, monthly, all-time

### Caching Strategy
- **Redis Multi-Region**: Active-active replication across East US 2 and West US 2
- **Smart Cache Invalidation**: Update caches on score submissions
- **TTL Management**: Different expiration times for different leaderboard types
- **Read-Through Pattern**: Fetch from database if cache miss

### API Endpoints
- **REST APIs**: Query leaderboards, submit scores (via backend-api proxy)
- **GraphQL Support**: Flexible queries for complex leaderboard scenarios (future)
- **Rate Limiting**: Protect against abuse and excessive polling

## 🛠️ Tech Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Runtime | .NET 8 | High-performance, cross-platform backend |
| Web Framework | ASP.NET Core 8 | RESTful APIs and middleware |
| Real-time | SignalR Core | WebSocket-based push notifications |
| Caching | Redis (Azure Cache) | Multi-region distributed cache |
| Database | Azure SQL / PostgreSQL | Persistent score storage (via backend-api) |
| Hosting | Azure Container Apps | Serverless container platform |
| Monitoring | Application Insights | APM and distributed tracing |
| Authentication | JWT Bearer | Token-based auth (issued by backend-api) |

## 📦 Project Structure

```
leaderboard-service/
├── src/
│   └── LeaderboardService/
│       ├── Controllers/              # REST API controllers
│       │   └── LeaderboardController.cs
│       ├── Hubs/                     # SignalR hubs
│       │   └── LeaderboardHub.cs
│       ├── Services/                 # Business logic
│       │   ├── ILeaderboardService.cs
│       │   ├── LeaderboardService.cs
│       │   └── CacheService.cs
│       ├── Models/                   # Data models
│       │   ├── LeaderboardEntry.cs
│       │   ├── Score.cs
│       │   └── LeaderboardQuery.cs
│       ├── Middleware/               # Custom middleware
│       │   └── RateLimitingMiddleware.cs
│       ├── Program.cs                # Application entry point
│       ├── appsettings.json          # Configuration
│       └── LeaderboardService.csproj # Project file
├── tests/
│   └── LeaderboardService.Tests/
│       ├── UnitTests/
│       └── IntegrationTests/
├── .github/
│   ├── workflows/
│   │   └── deploy-container-apps.yml
│   └── copilot-instructions.md
├── Dockerfile                         # Container image definition
├── .dockerignore
└── README.md

```

## 🔧 Development Setup

### Prerequisites

- .NET 8 SDK ([Download](https://dotnet.microsoft.com/download/dotnet/8.0))
- Docker Desktop (for local Redis)
- Azure CLI (for deployment)
- Visual Studio 2022 / VS Code / Rider

### Local Development

1. **Clone the repository**:
```bash
git clone https://github.com/colossus9/leaderboard-service.git
cd leaderboard-service
```

2. **Start local Redis** (via Docker):
```bash
docker run -d -p 6379:6379 --name redis-local redis:7-alpine
```

3. **Configure appsettings.Development.json**:
```json
{
  "Redis": {
    "ConnectionString": "localhost:6379"
  },
  "BackendApi": {
    "BaseUrl": "https://localhost:7001"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Debug"
    }
  }
}
```

4. **Restore dependencies**:
```bash
dotnet restore
```

5. **Run the service**:
```bash
cd src/LeaderboardService
dotnet run
```

6. **Test the service**:
```bash
# REST API
curl https://localhost:7002/api/leaderboard/global?limit=10

# SignalR (requires client SDK)
# See unity-client or frontend-web for examples
```

## 🌐 API Reference

### REST Endpoints

#### Get Global Leaderboard
```http
GET /api/leaderboard/global?limit=100&offset=0
```

**Response**:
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
```http
GET /api/leaderboard/regional/{region}?limit=50
```

**Regions**: `US_EAST`, `US_WEST`, `EU`, `ASIA`

#### Get Friends Leaderboard
```http
GET /api/leaderboard/friends?userId={userId}&limit=20
```

#### Get Event-Specific Leaderboard
```http
GET /api/leaderboard/event/{eventType}?limit=100
```

**Event Types**: `BullRiding`, `BarrelRacing`, `Roping`, `BroncRiding`

### SignalR Hub

#### Hub URL
```
https://leaderboard-service.azurecontainerapps.io/leaderboardhub
```

#### Client-Side Connection (C# / Unity)
```csharp
using Microsoft.AspNetCore.SignalR.Client;

var hubConnection = new HubConnectionBuilder()
    .WithUrl("https://leaderboard-service.azurecontainerapps.io/leaderboardhub")
    .WithAutomaticReconnect()
    .Build();

// Subscribe to leaderboard updates
hubConnection.On<LeaderboardUpdate>("LeaderboardChanged", update => {
    Console.WriteLine($"New leaderboard update: {update.Entries.Count} entries");
});

// Subscribe to specific user score updates
hubConnection.On<ScoreUpdate>("ScoreUpdated", update => {
    Console.WriteLine($"User {update.Username} scored {update.Score}");
});

await hubConnection.StartAsync();
```

#### JavaScript / React Client
```javascript
import * as signalR from '@microsoft/signalr';

const connection = new signalR.HubConnectionBuilder()
  .withUrl('https://leaderboard-service.azurecontainerapps.io/leaderboardhub')
  .withAutomaticReconnect()
  .build();

connection.on('LeaderboardChanged', (update) => {
  console.log('Leaderboard updated:', update);
  // Update UI with new leaderboard
});

connection.start();
```

#### Server-Side Hub Methods
```csharp
// Join leaderboard group (for filtered updates)
await hubConnection.InvokeAsync("JoinLeaderboard", "global");
await hubConnection.InvokeAsync("JoinLeaderboard", "regional_US_EAST");

// Leave leaderboard group
await hubConnection.InvokeAsync("LeaveLeaderboard", "global");
```

## 🧪 Testing

### Unit Tests

```bash
cd tests/LeaderboardService.Tests
dotnet test --filter "Category=Unit"
```

**Example Test**:
```csharp
[Fact]
public async Task GetGlobalLeaderboard_ReturnsTop100()
{
    // Arrange
    var mockCache = new Mock<ICacheService>();
    var service = new LeaderboardService(mockCache.Object);
    
    // Act
    var result = await service.GetGlobalLeaderboardAsync(limit: 100);
    
    // Assert
    Assert.Equal(100, result.Entries.Count);
    Assert.True(result.Entries.First().Rank == 1);
}
```

### Integration Tests

```bash
# Requires running Redis and backend-api
dotnet test --filter "Category=Integration"
```

### Load Testing

```bash
# Using k6 for SignalR load testing
k6 run tests/load/signalr-load-test.js
```

## 🚢 Deployment

### Azure Container Apps

**Development Environment**:
- Cost: ~$0-10/month (scale-to-zero when idle)
- Replicas: 0-2 (auto-scale on demand)
- Resources: 0.25 vCPU, 0.5 GB RAM per replica

**Production Environment**:
- Cost: ~$10-20/month (always-on)
- Replicas: 2-5 (auto-scale under load)
- Resources: 0.5 vCPU, 1 GB RAM per replica

### Container Build

```bash
# Build container image
docker build -t leaderboard-service:latest .

# Test locally
docker run -p 7002:8080 \
  -e Redis__ConnectionString="host.docker.internal:6379" \
  leaderboard-service:latest
```

### Deploy with Azure CLI

```bash
# Login to Azure
az login

# Deploy to Container Apps
az containerapp update \
  --name leaderboard-service \
  --resource-group dusty-plate-rg \
  --image ghcr.io/colossus9/leaderboard-service:latest \
  --set-env-vars \
    Redis__ConnectionString="[REDIS_CONNECTION_STRING]" \
    BackendApi__BaseUrl="https://backend-api.azurecontainerapps.io"
```

### GitHub Actions CI/CD

Pipeline automatically:
1. Builds Docker image on push to `main`
2. Pushes to GitHub Container Registry
3. Deploys to Azure Container Apps (dev/prod)

See `.github/workflows/deploy-container-apps.yml`

## 💰 Cost Breakdown

### Development Environment ($0-10/month)

| Resource | Configuration | Cost |
|----------|--------------|------|
| Container Apps | 0.25 vCPU, 0.5 GB, 0-2 replicas, scale-to-zero | $0-10/mo |
| Redis Cache | Shared with backend-api (East US 2) | $0 |
| Application Insights | 5 GB free tier | $0 |
| **TOTAL** | | **$0-10/month** |

### Production Environment ($10-20/month)

| Resource | Configuration | Cost |
|----------|--------------|------|
| Container Apps | 0.5 vCPU, 1 GB, 2-5 replicas, always-on | $10-20/mo |
| Redis Cache | Shared with backend-api (Premium C1) | $0 (shared cost) |
| Application Insights | ~10 GB data | $2-5/mo |
| **TOTAL** | | **$12-25/month** |

**Note**: Redis costs are shared across backend-api and leaderboard-service (see init repo for full cost breakdown).

## �� Security

### Authentication

- **JWT Tokens**: Issued by backend-api, validated by leaderboard-service
- **Token Validation**: RSA signature verification with shared public key
- **Claims-Based Authorization**: Check user roles and permissions

```csharp
// JWT validation in Program.cs
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options => {
        options.Authority = "https://backend-api.azurecontainerapps.io";
        options.Audience = "leaderboard-service";
        options.TokenValidationParameters = new TokenValidationParameters {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true
        };
    });
```

### Rate Limiting

- **Per-IP Limits**: 100 requests/minute for REST APIs
- **Per-User Limits**: 1000 SignalR messages/minute
- **Throttling**: Return 429 Too Many Requests with Retry-After header

### Redis Security

- **SSL/TLS**: All Redis connections encrypted
- **Authentication**: Redis password stored in Azure Key Vault
- **Network Isolation**: Redis accessible only from Container Apps subnet

## 📊 Monitoring

### Application Insights

Key metrics tracked:
- **API Response Times**: P50, P95, P99 latencies
- **SignalR Connections**: Active connections, connection failures
- **Cache Hit Rate**: Redis cache efficiency
- **Error Rate**: Exceptions and failed requests
- **Dependency Calls**: Backend-api and Redis latencies

### Logging

Structured logging with Serilog:
```csharp
Log.Information("Leaderboard updated {EventType} {Region} {EntryCount}", 
    eventType, region, entries.Count);
```

### Alerts

- **High Error Rate**: > 5% errors in 5 minutes
- **Slow Responses**: P95 latency > 500ms
- **SignalR Disconnections**: > 10% clients disconnected
- **Redis Connection Failures**: Any Redis connection errors

## 🔄 Integration with Other Services

### Backend API Integration

Leaderboard service **does not** directly access the database. All score submissions go through backend-api:

```
Unity Client ──[Submit Score]──▶ Backend API ──[Validate & Store]──▶ Database
                                        │
                                        └──[Notify]──▶ Leaderboard Service
                                                            │
                                                            └──[Broadcast]──▶ SignalR Clients
```

**Backend API Callback**:
```csharp
// Backend API calls leaderboard service after storing score
POST https://leaderboard-service.azurecontainerapps.io/api/leaderboard/notify
{
  "userId": "abc123",
  "score": 9875.5,
  "eventType": "BullRiding",
  "region": "US_EAST"
}
```

### Redis Caching Strategy

**Cache Keys**:
- `leaderboard:global` - Global top 100
- `leaderboard:regional:{region}` - Regional top 50
- `leaderboard:event:{eventType}` - Event-specific top 100
- `leaderboard:friends:{userId}` - User's friends leaderboard

**TTL Values**:
- Global: 60 seconds
- Regional: 60 seconds
- Event-specific: 120 seconds
- Friends: 300 seconds (5 minutes)

**Invalidation**: On score submission, invalidate affected cache keys

## 🚀 Performance Optimization

### SignalR Scaling

- **Azure SignalR Service**: Consider migrating to Azure SignalR Service for > 1000 concurrent connections
- **Connection Pooling**: Reuse database connections
- **Message Batching**: Batch leaderboard updates every 5 seconds to reduce broadcasts

### Redis Optimization

- **Pipelining**: Batch Redis commands to reduce round trips
- **Read-Through Caching**: Automatically populate cache on miss
- **Lua Scripts**: Atomic operations for complex cache updates

### Database Queries

- **Indexed Columns**: Ensure `score`, `eventType`, `region` columns are indexed
- **Materialized Views**: Pre-aggregate top scores for faster queries
- **Query Caching**: Cache frequent queries at database level

## 📚 Documentation

- [ASP.NET Core SignalR](https://learn.microsoft.com/en-us/aspnet/core/signalr/introduction)
- [Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/)
- [Azure Cache for Redis](https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/)
- [.NET 8 Documentation](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-8)

## 🤝 Contributing

See [init repository](https://github.com/dusty-plate/init) for contribution guidelines and architecture documentation.

## 📝 License

MIT License - See LICENSE file for details

## 🔗 Links

- [Backend API](https://github.com/dusty-plate/backend-api)
- [Unity Client](https://github.com/colossus9/unity-client)
- [Frontend Web](https://github.com/dusty-plate/frontend-web)
- [Project Documentation](https://github.com/dusty-plate/init)

---

**Status**: 🚧 Repository initialized - .NET 8 project structure coming soon

**Last Updated**: November 16, 2025
