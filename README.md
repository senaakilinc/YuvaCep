# YuvaCep

YuvaCep is a cross-platform mobile app that connects preschool teachers and parents. Teachers share each child's day, monthly plans and announcements; parents follow everything from their phone.

The project consists of a **.NET MAUI** mobile client and an **ASP.NET Core Web API** backed by **PostgreSQL**. It was built as a team project by three developers.

> The app interface is in Turkish.

## Features

**For teachers**
- Create a class and manage its students
- Fill in daily reports covering mood, meals, sleep and activities
- Publish class announcements
- Upload monthly lesson programs and meal lists as images
- Create monthly activity charts and track badge progress across the class

**For parents**
- Link to a child with a reference code
- Read daily reports, announcements, lesson programs and meal lists
- Complete activities with the child on a puzzle-style monthly chart
- Collect badges after 1, 5, 10 and 20 active days
- Update contact details and password

**Backend**
- JWT authentication with separate Teacher and Parent roles
- Salted HMAC-SHA512 password hashing
- Parent feedback endpoints with priority filtering and teacher responses (API only)
- Swagger UI for exploring the API

## Tech stack

| Layer | Technologies |
|---|---|
| Mobile | .NET MAUI, C#, XAML, MVVM, CommunityToolkit.Mvvm, CommunityToolkit.Maui |
| API | ASP.NET Core Web API (.NET 10), JWT Bearer, Swagger |
| Data | PostgreSQL, Entity Framework Core 10 (Npgsql) |

## Project structure

```
YuvaCep.Mobile        .NET MAUI app (views, view models, API services)
YuvaCep.Api           REST API controllers and configuration
YuvaCep.Application   DTOs and business services
YuvaCep.Domain        Entities and enums
YuvaCep.Persistence   EF Core DbContext and migrations
```

## Getting started

**Requirements:** .NET 10 SDK with the MAUI workload, PostgreSQL, and an Android emulator.

1. Clone the repository.

   ```bash
   git clone https://github.com/senaakilinc/YuvaCep.git
   cd YuvaCep
   ```

2. In `YuvaCep.Api/appsettings.Development.json`, set your own database connection and JWT key. The key must be at least 64 characters long. Do not commit real credentials.

   ```json
   "ConnectionStrings": {
     "DefaultConnection": "Host=localhost;Port=5432;Database=YuvaCepDb;Username=postgres;Password=YOUR_PASSWORD"
   },
   "Jwt": {
     "Key": "YOUR_JWT_KEY",
     "Issuer": "http://localhost:5000",
     "Audience": "http://localhost:5000"
   }
   ```

3. Create the database.

   ```bash
   dotnet tool install --global dotnet-ef
   dotnet ef database update --project YuvaCep.Persistence --startup-project YuvaCep.Api/YuvaCep.Api.csproj
   ```

4. Run the API. Swagger opens at `http://localhost:5000/swagger`.

   ```bash
   dotnet run --project YuvaCep.Api/YuvaCep.Api.csproj
   ```

5. Open `YuvaCep.sln` in Visual Studio, select `YuvaCep.Mobile` and run it on an Android emulator. The app reaches the API through `http://10.0.2.2:5000`; to use a physical phone, change `BaseUrl` in `YuvaCep.Mobile/Services/Constants.cs`.

## Team

| Developer | Main contributions |
|---|---|
| [Emin Badur](https://github.com/eminbadur) | Mobile app screens and API integration, daily reports, calendar pages, activity charts, puzzle and badge flow |
| [Sena Kılınç](https://github.com/senaakilinc) | Project architecture, authentication, announcement and feedback services |
| [Neda Filiz Saygılı](https://github.com/nedasaygili) | Database design and migrations, PostgreSQL and Azure setup, badge data model |
