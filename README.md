# OnlyFriends

A web app for creating events, inviting friends and managing who joins. Built with ASP.NET Core MVC (.NET 10), Entity Framework Core and PostgreSQL.

## Run locally

You need the .NET 10 SDK and Docker.

1. Start PostgreSQL: `docker compose up -d`
2. Set your local secrets. Use the database user and password from `docker-compose.yml`, and any random text of 32 characters or more for the key:

   ```
   dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Port=5432;Database=onlyfriendsDb;Username=YOUR_DB_USER;Password=YOUR_DB_PASSWORD"
   dotnet user-secrets set "Jwt:Key" "YOUR_RANDOM_KEY"
   ```

3. Start the app: `dotnet run`, then open https://localhost:5212. Migrations run on startup.

**Use a local database only.** In Development, the app deletes and recreates the database if the `Events` table is missing. Never point it at the production database.

Events need a category. Create one first by sending a POST request to `/api/category` with the body `{"categoryName": "Running"}`.

## Configuration

Secrets are never stored in this repo. `appsettings.Example.json` lists every setting.

| Setting | Local | Production (Azure App Service) |
|---|---|---|
| Database connection | user-secrets | `ConnectionStrings__DefaultConnection` |
| JWT signing key | user-secrets | `Jwt__Key` |
| JWT issuer and audience | `appsettings.json` | `Jwt__Issuer`, `Jwt__Audience` (optional) |

The app does not start in production without the connection and the key.

## Structure

| Folder | What is inside |
|---|---|
| `Controllers/` | MVC pages, plus JSON endpoints in `Controllers/Api/` |
| `Services/` | Users, events, categories, notifications, reminder background job |
| `Models/` | Entities, DTOs and view models |
| `Data/`, `Migrations/` | Database context and migrations |
| `Views/`, `wwwroot/` | Pages and static files |

## Deploy

Every push to `main` runs `.github/workflows/main_onlyfriends.yml`, which builds the app and deploys it to Azure.
