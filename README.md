<p align="center"><img src="docs/assets/banner.svg" width="100%" alt="Weather API: ASP.NET Web API that stores a city search history"></p>

The backend of a technical test from late 2021: a small ASP.NET Web API in C# that saves the cities a user searches for and returns that history. The React front end of the same test lives in [lab-techtest-weather-front](https://github.com/Fozzy3/lab-techtest-weather-front). Made by Carlos Mora.

> **Status:** finished in 2021. Kept as an archive; not maintained.

## What it does

- `GET /api/usuario` returns every saved search (id, city, date) through the `usp_listar` stored procedure.
- `POST /api/usuario` with `{ "Ciudad": "...", "Otro": "..." }` saves a search through `usp_registrar`; the front end sends the date in `Otro`.
- Enables CORS for any origin so the React app can call it from another port.
- Talks to SQL Server with plain ADO.NET (`SqlConnection`, `SqlCommand`), no ORM.

```mermaid
flowchart LR
  F[React front end] -->|GET / POST /api/usuario| A[ASP.NET Web API]
  A -->|stored procedures| D[(SQL Server DBNICEPEOPLE)]
```

## Stack

C# · ASP.NET Web API 5.2 on .NET Framework 4.7.2 · ADO.NET · SQL Server Express · Visual Studio 2019

## Run it

Untested since 2021. The SQL scripts that create the `DBNICEPEOPLE` database, the `CIUDADES` table and the two stored procedures are in the front-end repository, under `SQL/`.

1. Run those scripts on a local SQL Server.
2. Edit the connection string in `Backend/Data/Conexion.cs`; it points to the author's machine and uses Windows authentication.
3. Open `ApiClima.sln` in Visual Studio 2019 and start it with IIS Express. A browser tab opens when the server is up. The front end expects it at `https://localhost:44378`.

## Structure

```
ApiClima.sln          Visual Studio solution
Backend/
  App_Start/          Web API routes and CORS
  Controllers/        UsuarioController (GET and POST)
  Data/               connection string and stored procedure calls
  Models/             city and search history classes
  Web.config          ASP.NET settings
```

## Credits

Carlos Mora.
