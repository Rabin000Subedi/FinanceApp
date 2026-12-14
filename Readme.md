# FinanceApp

An ASP.NET Core MVC personal expense tracking web application built with .NET 10.0, Entity Framework Core, MySQL, and Chart.js.

## Features

- **Expense Management:** Create new expenses and view all recorded entries in a structured table (`Description`, `Amount`, `Category`, `Date`).
- **Service Layer Architecture:** Separates controller routing from database operations using `IExpensesService` and `ExpensesService` with asynchronous EF Core calls (`async` / `await`).
- **Category Breakdown Chart:** Fetches aggregated category totals from `/Expenses/GetChart` and renders a pie chart using Chart.js.

## Tech Stack

- **Framework:** ASP.NET Core MVC (.NET 10.0)
- **ORM:** Entity Framework Core
- **Database:** MySQL
- **Frontend:** Razor Views, Bootstrap, and Chart.js

## Project Structure

- `Controllers/` — MVC controllers including `ExpensesController` (`Index`, `Create`, `GetChart`)
- `Data/` — `FinanceAppContext` and `Service/` (`IExpensesService`, `ExpensesService`)
- `Migrations/` — Entity Framework Core database migrations
- `Models/` — Domain models such as `Expense`
- `Views/Expenses/` — Razor views (`Index.cshtml`, `Create.cshtml`)

## Getting Started

### Prerequisites

- .NET SDK (`net10.0`)
- MySQL server running locally (default port `3306`)

### Setup & Run

1. **Configure the database connection:**
   Update `ConnectionStrings:DefaultConnection` in `appsettings.json` (or `appsettings.Development.json`) with your MySQL credentials and target database (`FinanceAppDb`):

   ```json
   {
     "ConnectionStrings": {
       "DefaultConnection": "Server=localhost;Port=3306;Database=FinanceAppDb;User=root;Password=YOUR_PASSWORD;"
     }
   }