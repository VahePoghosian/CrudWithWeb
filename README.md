# CrudWithWeb 🚀

<div align="left">
  <img src="https://img.shields.io/badge/.NET-5C2D91?style=for-the-badge&logo=.net&logoColor=white" alt=".NET" />
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white" alt="C#" />
  <img src="https://img.shields.io/badge/Entity_Framework-0078D4?style=for-the-badge&logo=microsoft-sql-server&logoColor=white" alt="Entity Framework" />
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white" alt="SQL Server" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
</div>

<br>

> A robust, scalable **CRUD (Create, Read, Update, Delete) RESTful Web API** built with modern .NET technologies.

## 📖 About The Project

**CrudWithWeb** is a backend application demonstrating best practices in API development using **C#** and **.NET Core**. It provides seamless data management, database integration using **Entity Framework Core**, and containerization support via **Docker**. This project serves as a foundational template for building reliable and scalable web services.

### ✨ Key Features
*   **RESTful Architecture:** Clean and standard API endpoints.
*   **Entity Framework Core:** Efficient database access and ORM management.
*   **Relational Database Integration:** Reliable and structured data storage using SQL.
*   **Dependency Injection:** Highly decoupled and maintainable architecture.
*   **Docker Ready:** Easy deployment and containerized execution.

---

## 🚀 Getting Started

Follow these instructions to get a copy of the project up and running on your local machine for development and testing.

### Prerequisites

*   [.NET 8.0 SDK](https://dotnet.microsoft.com/download) (or your targeted version)
*   SQL Server (or your preferred SQL database provider)
*   [Docker Desktop](https://www.docker.com/products/docker-desktop) *(optional, for containerization)*

### Installation

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/VahePoghosian/CrudWithWeb.git](https://github.com/VahePoghosian/CrudWithWeb.git)
    cd CrudWithWeb
    ```

2.  **Update Database Connection:**
    Navigate to `appsettings.json` (or `appsettings.Development.json`) and update your SQL connection string:
    ```json
    "ConnectionStrings": {
      "DefaultConnection": "Server=YOUR_SERVER;Database=CrudWebDb;Trusted_Connection=True;TrustServerCertificate=True;"
    }
    ```

3.  **Apply Entity Framework Migrations:**
    ```bash
    dotnet ef database update
    ```

4.  **Run the application:**
    ```bash
    dotnet run
    ```
    *The API will be available at `https://localhost:5001` or `http://localhost:5000` (check `launchSettings.json` for exact ports).*

---

## 📡 API Endpoints

Below is an overview of the core endpoints. *(Note: Adjust `/api/items` to match your actual controller routing, e.g., `/api/users` or `/api/products`)*.

| HTTP Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/items` | Retrieves a list of all items |
| `GET` | `/api/items/{id}` | Retrieves a specific item by its ID |
| `POST` | `/api/items` | Creates a new item |
| `PUT` | `/api/items/{id}`| Updates an existing item |
| `DELETE`| `/api/items/{id}`| Deletes an item from the database |

---

## 🐳 Docker Support

To run the application using Docker, ensure Docker Desktop is running, then build and run the image with the following commands:

```bash
# Build the Docker image
docker build -t crudwithweb .

# Run the container mapping port 8080 to the container's port 80
docker run -d -p 8080:80 --name my-crud-api crudwithweb
