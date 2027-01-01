<p align="center">
  <img src="wwwroot/Images/logo.jpeg" alt="TurboFood logo" width="220">
</p>

<h1 align="center">TurboFood</h1>

<p align="center">
  An office canteen management system that replaces queues and paper orders with online ordering.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/.NET_9-512BD4?logo=dotnet&logoColor=white" alt=".NET 9">
  <img src="https://img.shields.io/badge/ASP.NET_Core_MVC-512BD4?logo=dotnet&logoColor=white" alt="ASP.NET Core MVC">
  <img src="https://img.shields.io/badge/SQL_Server-CC2927" alt="SQL Server">
  <img src="https://img.shields.io/badge/Bootstrap_5-7952B3?logo=bootstrap&logoColor=white" alt="Bootstrap 5">
</p>

TurboFood is designed for offices in Bangladesh. Employees see the day's menu, order meals and follow the status of each order. Canteen admins manage the menu and handle the day's orders in one place.

## Features

**Employees**
- Register, log in and view a profile
- See today's menu, search it and filter by category
- Check the price and availability of each item
- Add items to a cart and change quantities
- Check out with a choice of payment method (demo form, no real payment is taken)
- View order history and status
- Download an invoice as a PDF
- Rate items from 1 to 5 stars, leave a review and edit it later

**Admins**
- Add, edit and delete menu items
- Mark items as available or unavailable
- Search the full menu by name, category or date
- See all of today's orders
- Mark orders as completed, pending or cancelled

## How an order works

```mermaid
flowchart LR
    A[Browse today's menu] --> B[Add to cart]
    B --> C[Check out]
    C --> D[Order saved as Pending]
    D --> E{Admin reviews}
    E -->|Complete| F[Completed]
    E -->|Cancel| G[Cancelled]
    F --> H[Employee sees status and downloads invoice]
    G --> H
```

## Tech stack

| Layer | Tools |
| --- | --- |
| Backend | ASP.NET Core MVC on .NET 9, C# |
| Frontend | Razor views, Bootstrap 5, JavaScript |
| Database | SQL Server with Entity Framework Core 9 |
| Authentication | ASP.NET Core Identity with Admin and User roles |
| PDF invoices | jsPDF and html2canvas |

## Database

```mermaid
erDiagram
    USERS ||--o{ ORDERS : places
    ORDERS ||--|{ ORDER_ITEMS : contains
    MENU_ITEMS ||--o{ ORDER_ITEMS : "ordered as"
    USERS ||--o{ FEEDBACK : writes
    MENU_ITEMS |o--o{ FEEDBACK : receives
```

The database also has `Payments` and `Vendors` tables, which are ready for future features.

## Getting started

### Requirements

- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- SQL Server or SQL Server Express
- Visual Studio 2022 (optional)

### Run the project

1. Clone the repository:

   ```bash
   git clone https://github.com/Ahnaf152020/Turbo_Food_Main.git
   cd Turbo_Food_Main
   ```

2. In `appsettings.json`, replace `YOUR_SERVER` with your SQL Server name:

   ```json
   "ConnectionStrings": {
     "Default": "Server=YOUR_SERVER\\SQLEXPRESS;Database=TurboFood;Trusted_Connection=True;MultipleActiveResultSets=true;TrustServerCertificate=true"
   }
   ```

3. Start the app:

   ```bash
   dotnet run
   ```

4. Open `http://localhost:5105`.

The first run creates the database, sample menu items, both roles and an admin account. You don't need to run migrations. The admin login is set in `Services/SeedService.cs`; change it before you deploy the app.

> **Menu looks empty?** Employees only see items added that day. Log in as an admin and add a new item to fill today's menu.

## Project structure

```text
Turbo_Food_Main/
├── Controllers/    # Account, menu, orders and feedback
├── Data/           # Entity Framework database context
├── Database/       # SQL script with sample data
├── Migrations/     # Entity Framework migrations
├── Models/         # Database entities
├── Services/       # Creates roles, admin and sample data
├── ViewModels/     # Form and page models
├── Views/          # Razor pages
├── wwwroot/        # CSS, JavaScript and images
└── Program.cs      # App entry point
```

## Future work

- Connect a real payment gateway and save payment records
- Add a vendor dashboard
- Add sales reports for admins
- Deploy the app online

## UI design

[View the Figma design](https://www.figma.com/design/TbF5Q497i2OSwc5hPm5JcW/Turbo-Food?node-id=0-1&p=f&t=1Kcgdsl8tUR1hGRX-0)

## Team

| ID | Name | Email | Role |
| --- | --- | --- | --- |
| 20220104040 | Ahnaf Amer | ahnafamer15@gmail.com | Lead (Backend) |
| 20220104027 | Khaled Hasan Ratin | Khaled.cse.20220104027@aust.edu | Backend |
| 20220104051 | Lamisa Rahman Zimy | lamisa.cse.20220104051@aust.edu | Frontend |
| 20220104026 | Tasfia Jannat | tasfia.cse.20220104026@aust.edu | Frontend |

Built as a course project for CSE 3200 at Ahsanullah University of Science and Technology (AUST).
