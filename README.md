<div align="center">

# AdvancedEFCoreAPI

### Advanced Entity Framework Core Concepts in ASP.NET Core

A RESTful Web API demonstrating practical Entity Framework Core techniques for building reliable, efficient, and data-safe applications.

<br/>

![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-Backend-239120?style=for-the-badge&logo=csharp&logoColor=white)
![EF Core](https://img.shields.io/badge/Entity_Framework_Core-10-512BD4?style=for-the-badge)
![SQL Server](https://img.shields.io/badge/SQL_Server-Database-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![API](https://img.shields.io/badge/REST-API-009688?style=for-the-badge)

<br/>

**[GitHub Repository](https://github.com/esraahamada260/AdvancedEFCoreAPI)** · **[LinkedIn](https://www.linkedin.com/in/esraa-hamada-3494b6245/)**

</div>

---

## Overview

**AdvancedEFCoreAPI** is an ASP.NET Core Web API built with **.NET 10** that demonstrates advanced Entity Framework Core concepts through a product and category management system.

The project focuses on more than basic CRUD operations. It demonstrates how to protect data integrity, handle concurrent updates, improve query performance, and manage deleted records without permanently removing them from the database.

Products are associated with categories through a **One-to-Many relationship**, while several EF Core features are applied to make data operations more reliable and efficient.

## Key Features

- **Product Management:** Create, update, retrieve, and delete products.
- **Category Management:** Retrieve and create product categories.
- **Pagination:** Retrieve products in manageable pages.
- **Soft Delete:** Mark products as deleted without permanently removing their records.
- **Global Query Filters:** Automatically exclude soft-deleted products from normal queries.
- **Optimistic Concurrency:** Detect conflicting updates using SQL Server `RowVersion`.
- **Data Validation:** Validate incoming requests and ensure referenced categories exist.
- **Database Constraints:** Configure relationships and deletion behavior using Fluent API.
- **Performance Optimization:** Use DTO projection and `AsNoTracking()` for read operations.

## Tech Stack

| Technology | Purpose |
|---|---|
| C# | Main programming language |
| .NET 10 | Application framework |
| ASP.NET Core Web API | RESTful API development |
| Entity Framework Core 10 | ORM and data access |
| SQL Server | Relational database |
| Fluent API | Entity configuration and relationships |
| Data Annotations | Input validation |
| Swagger / OpenAPI | API documentation and testing |
| EF Core Migrations | Database schema management |

## Architecture & Data Relationship

The application follows a straightforward Web API structure with separate folders for controllers, models, DTOs, data access, and migrations.

### One-to-Many Relationship

A category can contain multiple products, while each product belongs to one category.

```mermaid
erDiagram
    CATEGORY ||--o{ PRODUCT : contains

    CATEGORY {
        int Id PK
        string Name
    }

    PRODUCT {
        int Id PK
        string Name
        decimal Price
        int CategoryId FK
        bool IsDeleted
        byte[] RowVersion
    }
```

## Advanced Entity Framework Core Concepts

### 1. Soft Delete

Instead of permanently deleting a product, the API marks it as deleted by setting `IsDeleted` to `true`.

**Benefits:**
- Preserves historical records in the database.
- Prevents accidental permanent data loss.
- Allows deleted records to remain available for potential recovery.

### 2. Global Query Filters

A Global Query Filter is configured to automatically exclude products where `IsDeleted` is `true`.

This means normal product queries return only active products without requiring an additional condition in every query.

### 3. Optimistic Concurrency

The project uses SQL Server `RowVersion` to detect conflicting updates.

When multiple users attempt to modify the same product, the API can detect whether the record has changed since it was retrieved.

If another update has already modified the record, the conflicting operation returns:

**HTTP 409 — Conflict**

This helps prevent accidental overwriting of newer data.

### 4. Fluent API Configuration

Entity relationships and database constraints are configured using EF Core Fluent API.

This includes:
- One-to-Many relationship between Categories and Products.
- Restrict Delete behavior to prevent deleting categories that still have associated products.
- Database configuration and constraints.

### 5. Query Performance Optimization

The project applies several techniques to improve data retrieval:

| Technique | Purpose |
|---|---|
| DTO Projection | Retrieves only the required fields instead of entire entities |
| `AsNoTracking()` | Reduces tracking overhead for read-only queries |
| Pagination | Limits the number of records returned per request |
| Indexing | Adds an index on product names to support efficient lookups |

### 6. Database Migrations

EF Core Migrations are used to create and update the database schema based on the application's entity configurations.

---

## API Endpoints

### Categories

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/categories` | Retrieve all categories |
| POST | `/api/categories` | Create a new category |

### Products

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/products?pageNumber=1&pageSize=10` | Retrieve products with pagination |
| POST | `/api/products` | Create a new product |
| PUT | `/api/products/{id}` | Update an existing product |
| DELETE | `/api/products/{id}` | Soft-delete a product |

### Pagination Example

**Request:**

```http
GET /api/products?pageNumber=1&pageSize=10
```

Pagination allows clients to retrieve products in smaller groups instead of loading all records at once.

### Validation

The API validates incoming data and checks category existence before creating or updating products.

This helps ensure that:
- Required product data is provided.
- Product values satisfy the defined validation rules.
- The referenced category exists before saving the product.

---

## Project Structure

```text
AdvancedEFCoreAPI/
│
├── Controllers/
│   ├── CategoriesController.cs
│   └── ProductsController.cs
│
├── DTOs/
│   ├── Category DTOs
│   └── Product DTOs
│
├── Data/
│   └── ApplicationDbContext.cs
│
├── Migrations/
│   └── EF Core Migrations
│
├── Models/
│   ├── Category.cs
│   └── Product.cs
│
├── Properties/
│
├── Program.cs
├── appsettings.json
├── appsettings.Development.json
└── AdvancedEFCoreAPI.csproj
```

---

## Getting Started

Follow these steps to run the project locally.

### Prerequisites

Make sure you have:

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- SQL Server
- Visual Studio or Visual Studio Code
- EF Core CLI tools

### 1. Clone the Repository

```bash
git clone https://github.com/esraahamada260/AdvancedEFCoreAPI.git
```

### 2. Navigate to the Project Directory

```bash
cd AdvancedEFCoreAPI
```

### 3. Configure the Database Connection

Update the `DefaultConnection` connection string in `appsettings.json` to match your SQL Server configuration.

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=YOUR_SERVER;Database=AdvancedEFCoreDB;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

Replace `YOUR_SERVER` with your SQL Server instance name.

### 4. Apply Database Migrations

```bash
dotnet ef database update
```

If the EF Core CLI tool is not installed, install it using:

```bash
dotnet tool install --global dotnet-ef
```

### 5. Run the Application

```bash
dotnet restore
dotnet run
```

### 6. Explore the API

When running in the Development environment, Swagger UI is available at:

```text
https://localhost:<port>/swagger
```

Use Swagger to explore and test the available API endpoints.

---

## Future Improvements

Potential enhancements for future versions:

- Add a product details endpoint (`GET /api/products/{id}`).
- Add filtering and sorting capabilities.
- Implement automated unit and integration tests.
- Add authentication and authorization.
- Introduce structured logging and centralized exception handling.

---

## Author

<div align="center">

### Esraa Hamada

Junior Full-Stack .NET Developer

[![GitHub](https://img.shields.io/badge/GitHub-esraahamada260-181717?style=for-the-badge&logo=github)](https://github.com/esraahamada260)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/esraa-hamada-3494b6245/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-8A5CF6?style=for-the-badge&logo=googlechrome&logoColor=white)](https://esraahamada260.github.io/portfolio/)

</div>

---

<div align="center">

**Built with C#, ASP.NET Core, and Entity Framework Core.**

</div>
