# Slovo

**Slovo** (*слово*, "word") is a personal vocabulary notebook for Slavic speakers working in **Russian, Serbian and English**.
Users build their own vocabularies, add words with definitions, pronunciation and notes, and practice them.
It also includes **Cyrillic alphabet practice** for heritage speakers.

> 🚧 Early stage: this repository currently contains the project skeleton only. Features are not built yet.

## Tech stack

| Layer    | Technology                                                        |
|----------|-------------------------------------------------------------------|
| Frontend | Angular (latest), standalone components                           |
| Backend  | ASP.NET Core Web API (.NET 10), Clean Architecture + CQRS (MediatR) |
| Database | Microsoft SQL Server via Entity Framework Core                    |
| Auth     | Google sign-in *(planned)*                                        |
| Hosting  | Azure *(planned)*                                                 |

## Repository layout

```
/backend    .NET solution (Domain, Application, Infrastructure, Api, Tests)
/frontend   Angular app
/docs       Project documentation
```

See [CLAUDE.md](CLAUDE.md) for architecture, conventions and contribution rules.

## Prerequisites

- [.NET SDK 10](https://dotnet.microsoft.com/download)
- [Node.js](https://nodejs.org/) (a version supported by the current Angular CLI) and npm
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (for the local SQL Server)

## Getting started

Run instructions will be added as the backend, frontend and database setup land.
