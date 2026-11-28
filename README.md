# MovieTickets

This repository is an early ASP.NET Core MVC prototype with movie-related model classes. The current website still uses the default welcome page; movie browsing, cinema administration, ticket booking, and checkout workflows are not implemented.

## Current contents

- ASP.NET Core MVC home, privacy, and error pages.
- Model classes for movies, actors, cinemas, producers, and movie categories.
- An Entity Framework Core `AppDbContext` shell.

The context currently has no entity sets, and the application does not configure a database provider or include EF Core migrations. The model types are not yet wired into working database-backed screens.

## Technology and prerequisites

- .NET 6 SDK
- Git

The project targets .NET 6 and references Entity Framework Core 6.

## Run the current MVC shell

From the repository root:

```bash
dotnet restore MovieTickets.sln
dotnet run --project MovieTickets/MovieTickets.csproj
```

This starts the current MVC application. It does not enable movie or ticket functionality.

## Project structure

- `MovieTickets/Controllers` — currently contains the default home controller
- `MovieTickets/Models` — movie, actor, cinema, and producer model types
- `MovieTickets/Data` — the current EF Core context shell
- `MovieTickets/Views` — MVC views
- `MovieTickets/MovieTickets.csproj` — target framework and dependencies

## Project status and testing

This is a prototype scaffold. A database provider, entity configuration, migrations, and application workflows would be needed to turn the model types into a functioning movie-ticket application. No automated test project is present. No project commands or tests were run during this review.

## License

No license file is present in the repository, so usage and redistribution terms are not specified.
