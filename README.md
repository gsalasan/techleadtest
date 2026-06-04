# Tech Lead Test — Assignment Projects

Two assignments:

1. **VueJS + ExpressJS** — Full-stack app with PostgreSQL, user auth, and OTP login
2. **C# on Linux** — REST API + WebSocket echo server via Docker

---

## Prerequisites

| Tool | Version | Purpose |
|---|---|---|
| Node.js | >= 22 (v22.22.3 tested) | Express backend + Vue frontend |
| npm | >= 10 | Package manager |
| PostgreSQL | 14+ | Backend database |
| Docker | 24+ | C# containerization |
| .NET SDK | 8.0 (in Docker only) | C# build — not needed locally |

---

## Assignment 1: VueJS + ExpressJS

### Architecture

```
express-template/       ← Backend monorepo
├── apps/sample-api/    ← Express API (port 3000)
├── scripts/dbdeploy/   ← DB migrations & seeds
└── common/             ← Shared auth, logger, services

vue-antd-template/      ← Frontend
└── apps/web-sample/    ← Vue + Ant Design UI (port 8080)
```

### 1.1 Backend Setup

#### 1.1.1 PostgreSQL

Ensure PostgreSQL is running and create the `postgres` role:

```bash
# Check status
brew services list | grep postgresql

# Create postgres role if missing (for default .env connection string)
/usr/local/Cellar/postgresql@18/18.4/bin/psql -U geansalasan -d postgres \
  -c "CREATE ROLE postgres WITH LOGIN SUPERUSER PASSWORD 'postgres';"

# Verify
/usr/local/Cellar/postgresql@18/18.4/bin/psql -U postgres -d postgres -c 'SELECT 1;'
```

> **Note:** On macOS with Homebrew, the `postgres` database is typically owned by your macOS user (not `postgres`). The app's `.env` expects `postgresql://postgres:postgres@localhost:5432/postgres`.

#### 1.1.2 Switch to Node 22

The app requires Node >=22 (v20 causes `TypeError: key.startsWith is not a function` in the OTP flow).

```bash
# Install with nvm if needed
nvm install 22
nvm use 22
nvm alias default 22
node --version  # Should show v22.x.x
```

#### 1.1.3 Install Dependencies

```bash
cd express-template
npm i
```

#### 1.1.4 Database Migrations & Seeds

Create a temporary knexfile for real PostgreSQL connection:

**`scripts/dbdeploy/db-sample/knexfile-pg.js`**:
```js
export default {
  development: {
    client: 'pg',
    connection: 'postgresql://postgres:postgres@localhost:5432/postgres?sslmode=disable&timezone=UTC',
    pool: { min: 0, max: 5 },
  },
};
```

> **Why not PGlite?** The default setup uses `knex-pglite` (file-based PG-compatible), but the `.env` points to real PostgreSQL. Using real PG avoids a port conflict (both listen on 5432).

Install dbdeploy dependencies and run migrations:

```bash
cd scripts/dbdeploy
npm i

# Apply only the core migration files (not the 2026 audit/RBAC ones)
npx knex --knexfile db-sample/knexfile-pg.js migrate:up
npx knex --knexfile db-sample/knexfile-pg.js migrate:up

# Seed test users (skips RBAC/OpenFGA seeds)
npx knex --knexfile db-sample/knexfile-pg.js seed:run --specific=initial_users.js
```

Verify the seeded data:

```bash
/usr/local/Cellar/postgresql@18/18.4/bin/psql -U postgres -d postgres \
  -c 'SELECT id, email, "gaKey" FROM users;'
```

Expected:
```
 id |  email   |              gaKey
----+----------+----------------------------------
  1 | test     | IZDXCUDYNQ4ESMZZNY4HGZSDJRAVGZCO
  2 | ais-one  | IZDXCUDYNQ4ESMZZNY4HGZSDJRAVGZCO
  3 | aaronjxz | IZDXCUDYNQ4ESMZZNY4HGZSDJRAVGZCO
```

#### 1.1.5 Start the Backend

```bash
cd apps/sample-api
npm run start
```

You should see:
```
Env=development, Port=3000, https=false
knex CONNECTED(KNEXFILE_PG)
```

Verify:

```bash
curl http://127.0.0.1:3000/api/healthcheck
```

### 1.2 Frontend Setup

#### 1.2.1 Install Dependencies

```bash
cd vue-antd-template
npm i
cd apps
npm i
```

#### 1.2.2 Start the Frontend

```bash
cd apps
npm run sample
```

This starts the `web-sample` app on `http://127.0.0.1:8080`.

> **No config changes needed.** The `.env.development` file already sets `VITE_API_URL=http://127.0.0.1:3000` which matches the running backend.

### 1.3 Login & Dashboard

Two ways to log in:

#### Option A: Faked Login (bypasses backend)
1. Open `http://127.0.0.1:8080`
2. Check **"Force Login"** checkbox
3. Click **Login**
4. You'll be redirected to the Dashboard

#### Option B: Normal Login with OTP (full auth flow)
1. Ensure backend is running on port 3000
2. Open `http://127.0.0.1:8080`
3. Use the **Login** tab (not Faked Login)
4. Username: `test` (prefilled), Password: `test` (prefilled)
5. Click Login → OTP screen appears
6. OTP: `111111` (prefilled)
7. Click OTP → redirected to Dashboard

> **Troubleshooting:** If you get `TypeError: key.startsWith is not a function`, make sure you're running Node 22+ (not v20).

---

## Assignment 2: C# on Linux (Docker)

### Architecture

```
csharp-apps/
├── RestApi/              ← REST API (.NET 8)
│   ├── Program.cs        ← Minimal API: GET /, /health, /api/values
│   ├── RestApi.csproj
│   └── Dockerfile        ← Multi-stage build (sdk:8.0 → aspnet:8.0)
├── WebSocketApp/         ← WebSocket Echo Server (.NET 8)
│   ├── Program.cs        ← ws://host/ws echo endpoint + HTTP health
│   ├── WebSocketApp.csproj
│   └── Dockerfile
├── docker-compose.yml    ← Orchestrates both containers
└── .dockerignore
```

### 2.1 Project Files

#### REST API (`csharp-apps/RestApi/Program.cs`)

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => "Hello from C# REST API");
app.MapGet("/health", () => Results.Ok(new { status = "healthy", timestamp = DateTime.UtcNow }));
app.MapGet("/api/values", () => Results.Ok(new[] { "value1", "value2", "value3" }));

app.Run();
```

#### WebSocket App (`csharp-apps/WebSocketApp/Program.cs`)

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.UseWebSockets(new WebSocketOptions { KeepAliveInterval = TimeSpan.FromSeconds(30) });

app.Map("/ws", async (HttpContext context) =>
{
    if (context.WebSockets.IsWebSocketRequest)
    {
        var ws = await context.WebSockets.AcceptWebSocketAsync();
        var buffer = new byte[4096];
        while (ws.State == System.Net.WebSockets.WebSocketState.Open)
        {
            var result = await ws.ReceiveAsync(new ArraySegment<byte>(buffer), CancellationToken.None);
            if (result.MessageType == System.Net.WebSockets.WebSocketMessageType.Close)
                await ws.CloseAsync(System.Net.WebSockets.WebSocketCloseStatus.NormalClosure, "Closing", CancellationToken.None);
            else
                await ws.SendAsync(new ArraySegment<byte>(buffer, 0, result.Count), result.MessageType, result.EndOfMessage, CancellationToken.None);
        }
    }
    else
    {
        context.Response.StatusCode = 400;
        await context.Response.WriteAsync("Expected a WebSocket request");
    }
});

app.MapGet("/", () => "C# WebSocket Echo Server - connect to /ws");
app.MapGet("/health", () => Results.Ok(new { status = "healthy", service = "websocket", timestamp = DateTime.UtcNow }));

app.Run();
```

### 2.2 Docker Files

#### Dockerfile Pattern (used by both apps)

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY *.csproj .
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release -o /app

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime
WORKDIR /app
COPY --from=build /app .
ENV ASPNETCORE_URLS=http://+:5000
EXPOSE 5000
ENTRYPOINT ["dotnet", "<AppName>.dll"]
```

#### docker-compose.yml

```yaml
services:
  rest-api:
    build: ./RestApi
    ports:
      - "5002:5000"          # 5000 is macOS system port, use 5002
    container_name: csharp-rest-api
    restart: unless-stopped

  websocket-app:
    build: ./WebSocketApp
    ports:
      - "5003:5000"
    container_name: csharp-websocket
    restart: unless-stopped
```

> **Port note:** macOS uses ports 5000 (ControlCenter) and 5001 (Docker). Both C# apps listen on port 5000 inside the container, mapped to 5002 and 5003 on the host.

### 2.3 Build & Run

```bash
cd csharp-apps

# Build images (first run downloads .NET SDK images — 500MB+, takes several minutes)
docker compose build

# Start containers in background
docker compose up -d

# Verify both are running
docker ps
```

### 2.4 Verification

#### REST API

```bash
curl http://localhost:5002/
# → Hello from C# REST API

curl http://localhost:5002/health
# → {"status":"healthy","timestamp":"2026-05-31T..."}

curl http://localhost:5002/api/values
# → ["value1","value2","value3"]
```

#### WebSocket App (HTTP)

```bash
curl http://localhost:5003/
# → C# WebSocket Echo Server - connect to /ws

curl http://localhost:5003/health
# → {"status":"healthy","service":"websocket","timestamp":"..."}
```

#### WebSocket Echo

```bash
# Install wscat
npm install -g wscat

# Test echo
wscat -c ws://localhost:5003/ws
# > hello world
# < hello world
# > test message
# < test message
```

#### Verify Linux Platform

```bash
docker inspect csharp-rest-api --format='{{json .Platform}}'
# → "linux"

docker inspect csharp-websocket --format='{{json .Platform}}'
# → "linux"
```

### 2.5 Stop Containers

```bash
docker compose down
```

---

## Environment Details

| Component | Technology | Port | Notes |
|---|---|---|---|
| Backend | Express (Node 22) | 3000 | `apps/sample-api`, uses PostgreSQL |
| Frontend | Vue 3 + Ant Design | 8080 | `apps/web-sample`, Vite dev server |
| Database | PostgreSQL 18 | 5432 | Homebrew on macOS |
| C# REST API | .NET 8 (Docker/Linux) | 5002 | `csharp-apps/RestApi` |
| C# WebSocket | .NET 8 (Docker/Linux) | 5003 | `csharp-apps/WebSocketApp` |

## File Locations

```
techleadtest/
├── csharp-apps/           ← C# Docker projects
│   ├── RestApi/
│   ├── WebSocketApp/
│   └── docker-compose.yml
├── express-template/      ← Backend monorepo (cloned)
│   └── apps/sample-api/
├── vue-antd-template/     ← Frontend repo (cloned)
│   └── apps/web-sample/
└── README.md              ← This file
```

