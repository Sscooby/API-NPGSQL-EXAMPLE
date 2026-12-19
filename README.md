# API-NPGSQL-EXAMPLE

An evolving ASP.NET Core (.NET 10) + PostgreSQL (**Npgsql**) example repository for practicing and demonstrating common Web API modules and patterns.

This project is actively growing — it starts with authentication and rate limiting, and is structured to expand over time with additional API modules, endpoints, and patterns.

## Status & Implemented Modules

Currently included:

- **Authentication (JWT + BCrypt)** — User registration and login with raw `Npgsql` SQL queries, BCrypt password hashing, HMAC-SHA256 JWT generation, and `HttpOnly` session cookies.
- **Rate Limiting** — Fixed-window per-IP rate limiting policy (`"auth"`) protecting authentication endpoints.
- **Request Validation** — Data annotation validation on request DTOs (`RegisterRequest`, `LoginRequest`).

More modules, protected routes, and API patterns will be added over time as the repository grows.

> [!NOTE]
> Sections below describe what is **currently** implemented in the repository and will be updated as new modules are added.

## Tech Stack

- **Framework:** ASP.NET Core Web API (`net10.0`)
- **Database Driver:** `Npgsql` (`10.0.2`)
- **Password Hashing:** `BCrypt.Net-Next` (`4.1.0`)
- **Authentication:** `Microsoft.AspNetCore.Authentication.JwtBearer` (`10.0.5`)
- **Solution Format:** `API-NPGSQL-EXAMPLE.slnx`

## Current Project Structure

```text
API-NPGSQL-EXAMPLE/
├── Controllers/
│   └── AuthController.cs       # Auth module: register & login endpoints, JWT generation
├── Models/
│   ├── AuthResponse.cs         # Auth response DTO (id, email, username, token)
│   ├── LoginRequest.cs         # Login request DTO with validation attributes
│   └── RegisterRequest.cs      # Registration request DTO with validation attributes
├── Properties/
│   └── launchSettings.json     # Local HTTP/HTTPS launch profiles
├── Program.cs                  # Service registration, JWT, rate limiting, middleware
├── structure.sql               # PostgreSQL schema dump (public.users)
├── appsettings.json            # Default logging, connection string, and JWT settings
├── appsettings.Development.json
├── API-NPGSQL-EXAMPLE.csproj
└── API-NPGSQL-EXAMPLE.slnx
```

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/)
- [PostgreSQL](https://www.postgresql.org/) running and accessible

## Current Database Setup

The database schema is provided in `structure.sql` (dumped from PostgreSQL `18.3` with `pg_dump` `19.0`).

Create the database (`api-npgsql-example` by default) and restore the schema:

```bash
psql -U postgres -c 'CREATE DATABASE "api-npgsql-example";'
psql -U postgres -d api-npgsql-example -f structure.sql
```

### `public.users`

| Column | Type | Nullable | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | `integer` | No | `nextval('public.users_id_seq')` | Primary key (`users_pkey`) |
| `email` | `text` | No | — | Unique (`unique_email`) |
| `username` | `text` | No | — | Preserves display case; unique case-insensitively (`unique_username_lower` on `lower(username)`) |
| `password_hash` | `text` | No | — | BCrypt hash |
| `created_at` | `timestamp with time zone` | No | `now()` | Creation timestamp |

> Note: `structure.sql` contains `pg_dump` `\restrict` / `\unrestrict` directives and sets object ownership to `postgres`. If restoring into an older PostgreSQL client/server version or a different role, adjust accordingly.

## Configuration

Settings are read from `appsettings.json` (or overridden via environment variables / User Secrets):

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=api-npgsql-example;Username=postgres;Password=<your-password>;"
  },
  "Jwt": {
    "Key": "<your-secret-key>",
    "Issuer": "API",
    "Audience": "USER"
  }
}
```

| Key | Required | Description |
| --- | --- | --- |
| `ConnectionStrings:DefaultConnection` | Yes | PostgreSQL connection string used by `NpgsqlConnection`. |
| `Jwt:Key` | Yes | Symmetric key (UTF-8 bytes) used to sign and validate HMAC-SHA256 JWTs. |
| `Jwt:Issuer` | Yes | Token issuer (`ValidIssuer`). |
| `Jwt:Audience` | Yes | Token audience (`ValidAudience`). |

> Startup throws an `ArgumentNullException` if `Jwt:Key` is missing. `AuthController` also throws an `ArgumentNullException` if `Jwt:Key`, `Jwt:Issuer`, `Jwt:Audience`, or `ConnectionStrings:DefaultConnection` is missing.

## Running the Project

From the project root:

```bash
dotnet restore
dotnet run
```

To use the HTTPS launch profile:

```bash
dotnet run --launch-profile https
```

### Launch Profiles (`Properties/launchSettings.json`)

| Profile | URL(s) | Environment |
| --- | --- | --- |
| `http` | `http://localhost:5107` | `Development` |
| `https` | `https://localhost:7229`, `http://localhost:5107` | `Development` |

## Modules & Middleware (Current)

Middleware order currently configured in `Program.cs`:

1. `UseHttpsRedirection()`
2. `UseRateLimiter()`
3. `UseAuthentication()`
4. `UseAuthorization()`
5. `MapControllers()`

### Rate Limiting Module

Authentication endpoints currently use the `"auth"` fixed-window policy:

- **Partition key:** Client IP (`HttpContext.Connection.RemoteIpAddress`, fallback `"unknown"`)
- **Permit limit:** `7` requests per `1 minute`
- **Queue limit:** `0` (`QueueProcessingOrder.OldestFirst`)
- **Rejection status:** `429 Too Many Requests`

### Authentication Module (JWT & Session Cookie)

- Tokens are signed with **HMAC-SHA256** and expire after **30 days**.
- Claims included: `ClaimTypes.NameIdentifier` (user ID), `ClaimTypes.Name` (username), and `ClaimTypes.Email` (email).
- Token validation checks issuer, audience, lifetime, and signing key with `ClockSkew = TimeSpan.Zero`.
- **Dual token extraction:** `JwtBearerEvents.OnMessageReceived` supports both authentication methods — it uses the `Authorization: Bearer <token>` header when present, and falls back to the `session` cookie otherwise.
- Both auth endpoints return the JWT in the JSON response body (`token`) **and** set a `session` cookie with:
  - `HttpOnly = true`
  - `Secure = true`
  - `SameSite = SameSiteMode.Strict`
  - `Expires = DateTimeOffset.UtcNow.AddDays(30)`

## Implemented Endpoints

The endpoints below are what is currently available. New controllers and routes can be added alongside them as modules grow.

### Auth (`/api/auth`)

#### `POST /api/auth/register`

Registers a new user, hashes the password with BCrypt, inserts into `users`, sets the `session` cookie, and returns a JWT.

- **Rate limit:** `"auth"` (7 requests / minute / IP)
- **Normalization:** `identifier` is trimmed and lowercased (`ToLowerInvariant`) and matched against `email` or `LOWER(username)`; the stored username display casing is returned in the JWT and response.
- **Normalization:** `email` is trimmed and lowercased (`ToLowerInvariant`); `username` is trimmed while preserving display casing and checked case-insensitively via `LOWER(username)`.
- **Concurrency:** Unique-violation errors (`23505`) from `unique_email` and `unique_username_lower` are mapped to `409 Conflict`.

##### Request Body (`RegisterRequest`)

| Field | Type | Validation Rules |
| --- | --- | --- |
| `email` | `string` | Required, valid email address, length `5–254` |
| `username` | `string` | Required, length `3–50`, regex `^[a-zA-Z0-9_]+$` |
| `password` | `string` | Required, length `8–255`, at least one uppercase letter, one lowercase letter, one digit, and one special character (`[\W_]`) |
| `confirmPassword` | `string` | Required, must match `password` |

```json
{
  "email": "user@example.com",
  "username": "example_user",
  "password": "Password1!",
  "confirmPassword": "Password1!"
}
```

##### Responses

- **`200 OK`** (`AuthResponse`):
  ```json
  {
    "id": 1,
    "email": "user@example.com",
    "username": "example_user",
    "token": "<jwt-token>"
  }
  ```
- **`400 Bad Request`**: Model validation failure (automatic via `[ApiController]`).
- **`409 Conflict`**:
  ```json
  { "message": "Email already exists" }
  ```
  or
  ```json
  { "message": "Username already exists" }
  ```
- **`429 Too Many Requests`**: Rate limit exceeded.
- **`500 Internal Server Error`**: `"Failed to create user."` or RFC 7807 `Problem("Internal server error.")`.

---

#### `POST /api/auth/login`

Authenticates an existing user by **email or username**, verifies the BCrypt password hash, sets the `session` cookie, and returns a JWT.

- **Rate limit:** `"auth"` (7 requests / minute / IP)
- **Normalization:** `identifier` is trimmed and lowercased (`ToLowerInvariant`) and matched against `email` or `LOWER(username)`; the stored username display casing is returned in the JWT and response.

##### Request Body (`LoginRequest`)

| Field | Type | Validation Rules |
| --- | --- | --- |
| `identifier` | `string` | Required (matched against `email` or `username`) |
| `password` | `string` | Required |

```json
{
  "identifier": "user@example.com",
  "password": "Password1!"
}
```

##### Responses

- **`200 OK`** (`AuthResponse`):
  ```json
  {
    "id": 1,
    "email": "user@example.com",
    "username": "example_user",
    "token": "<jwt-token>"
  }
  ```
- **`400 Bad Request`**: Model validation failure (automatic via `[ApiController]`).
- **`401 Unauthorized`**:
  ```json
  { "message": "Username, email or password is incorrect." }
  ```
- **`429 Too Many Requests`**: Rate limit exceeded.
- **`500 Internal Server Error`**: RFC 7807 `Problem("Internal server error.")`.

## Current Notes & Roadmap Items

A few things to keep in mind for the current iteration (and areas naturally suited for upcoming updates):

- **Secrets in config:** `appsettings.json` currently contains a hardcoded JWT signing key and PostgreSQL credentials for local testing. Move these to `dotnet user-secrets` or environment variables outside of local development.
- **HTTPS cookie flag:** The `session` cookie has `Secure = true`, so browsers will only send/store it over HTTPS (use the `https` launch profile when testing cookies in a browser).
- **Protected endpoints & future modules:** Authentication and authorization middleware are already wired up, ready for `[Authorize]` routes and additional API modules (e.g., more endpoints, rate-limiting strategies, and reusable API patterns) as the project expands.
