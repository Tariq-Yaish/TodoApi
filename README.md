## Project Purpose:
This project was made to learn and build basic APIs in the ASP.NET framework.
# TodoApi

## Project Purpose
This project was made to learn and build basic APIs in the ASP.NET framework.

## Prerequisites
- [.NET 6.0 SDK](https://dotnet.microsoft.com/download/dotnet/6.0) or later.

## Getting Started

1. Clone the repository and navigate to the `TodoApi` folder:
   ```bash
   cd TodoApi
   ```

2. Build the project:
   ```bash
   dotnet build
   ```

3. Run the API:
   ```bash
   dotnet run
   ```

The API will be available at `https://localhost:7198` and `http://localhost:5266` (or similar ports, check your console output).

## API Endpoints Overview

This project includes two main API controllers:

- **TodoItems**: A simple CRUD (Create, Read, Update, Delete) API for managing Todo items. It uses an in-memory database.
  - `GET /api/TodoItems`
  - `POST /api/TodoItems`
  - `GET /api/TodoItems/{id}`
  - `PUT /api/TodoItems/{id}`
  - `DELETE /api/TodoItems/{id}`

- **WeatherForecast**: A sample endpoint that returns randomly generated weather data.
  - `GET /WeatherForecast`
