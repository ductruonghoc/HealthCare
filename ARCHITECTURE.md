# HealthCare — Architecture Overview

## Project Summary
HealthCare is an ASP.NET MVC web application that provides a small, fully automated healthcare system: appointment management, patient records, and doctor management. The app uses server-rendered Razor views, Bootstrap for UI, and Dapper + stored procedures for data access against MSSQL.

## Tech Stack
- ASP.NET MVC (C#)
- Razor views
- Dapper (lightweight ORM)
- Microsoft SQL Server (stored procedures)
- Bootstrap, jQuery for front-end
- Visual Studio / MSBuild

## High-level Architecture
- Presentation: Razor Views (Views/) + Layout and partials (Views/Shared).
- Application / Controllers: MVC Controllers handle HTTP requests, apply filters, validate and authorize, then call repositories.
- Business / Repositories: Repository layer (Repository/) encapsulates DB access using Dapper and stored procedures.
- Data: MSSQL database accessed via connection strings in Web.config; stored procedures perform CRUD.
- Cross-cutting: Filters/UserAuthenticationFilter for auth; ApplicationInsights for telemetry.

## Folder Structure & Responsibilities
- App_Start/
  - BundleConfig.cs, FilterConfig.cs, RouteConfig.cs — app bootstrapping and configuration.
- Content/ & Styles/ & fonts/
  - Static CSS assets (Bootstrap, Site styles, custom MasterStyle).
- Scripts/
  - JavaScript libraries (jQuery, Bootstrap, validation).
- Controllers/
  - AppointmentController.cs — appointment CRUD and list pages.
  - SettingsController.cs — doctor related operations (Add/Edit/List).
  - LoginController.cs — authentication pages.
  - HomeController.cs — dashboard/homepage.
- Filters/
  - UserAuthenticationFilter.cs — enforces authentication on controllers/actions.
- Models/
  - Domain models: Appointment.cs, Doctor.cs, Patient.cs, User.cs, Menu.cs.
- Repository/
  - BaseRepository.cs — shared DB access utilities.
  - DoctorRepository.cs, PatientRepository.cs, UserRepository.cs, MenuRepository.cs — data access implementations (Dapper + stored procedures).
- Views/
  - Razor pages organized by controller (Appointment/, Settings/, Login/, Home/).
  - Shared/ — _Layout.cshtml, partial menu and error pages.
- Root
  - Global.asax(.cs) — application lifecycle handlers.
  - Web.config, Web.{Debug|Release}.config — configuration and transforms.
  - packages.config — NuGet package references.
  - ApplicationInsights.config — telemetry settings.

## Request Flow (typical)
1. Client requests a URL.
2. Routing (RouteConfig) maps to Controller.Action.
3. Controller action optionally checks authentication via UserAuthenticationFilter.
4. Controller validates input, calls a Repository method.
5. Repository executes a stored procedure via Dapper, maps results to Model objects.
6. Controller returns a Razor View populated with model data.
7. Browser renders HTML/CSS/JS; client-side validation provided by jQuery validate where used.

## Data Layer Notes
- Repositories rely on stored procedures for CRUD (check Repository/ implementation).
- Dapper maps SQL results to POCO model classes under Models/.
- Keep connection strings secure and use transforms for environment-specific settings.

## Deployment & Build
- Restore NuGet packages (Visual Studio: Restore NuGet Packages or dotnet/nuget CLI).
- Build with Visual Studio or msbuild.
- Use publish profile or Web Deploy to publish to IIS / Azure Web App.
- Exclude/clean generated folders before committing: /bin, /obj, .vs/, *.user.

## Extensibility Guidelines
- Add new domain entities: create Model, Repository, Controller and Views folder.
- Use stored procedures for complex DB logic; call them from Repository via Dapper.
- Centralize shared logic in BaseRepository and filters.

## Troubleshooting & Tips
- If views do not update, clear Temporary ASP.NET files or rebuild solution.
- Enable SQL profiling / logging when debugging queries from repositories.
- Use ApplicationInsights for telemetry; check config before publishing to production.

## Useful Commands (Windows / Visual Studio)
- Restore packages: nuget restore HealthCare.sln
- Build: msbuild HealthCare.sln /p:Configuration=Release
- Clean temp files: rd /s /q .vs obj bin
