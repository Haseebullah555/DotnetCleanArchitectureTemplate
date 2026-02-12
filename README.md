🚀 .NET Clean Architecture Template with Swagger & User Management

A production-ready .NET Web API template built using Clean Architecture principles, featuring Swagger UI and a complete User Management system (Users, Roles, Permissions).
This template is designed to help developers start enterprise-level projects quickly with a clean, scalable, and maintainable structure.

✨ Features

✅ Clean Architecture (Best Practices)

✅ ASP.NET Core Web API

✅ Swagger / OpenAPI configured

✅ Complete User Management Module

Users

Roles

Permissions

Role-Permission Mapping

✅ JWT Authentication & Authorization

✅ Role-Based & Permission-Based Access Control

✅ Entity Framework Core

✅ Repository Pattern

✅ Dependency Injection

✅ SOLID Principles

✅ Scalable & Enterprise-Ready Structure

🧱 Architecture Overview

This project strictly follows Clean Architecture, ensuring low coupling and high maintainability.
src
│
├── Core
│   ├── Domain
│   │   ├── Entities
│   │   ├── Enums
│   │   └── Interfaces
│   │
│   └── Application
│       ├── DTOs
│       ├── Contracts
│       └── Features
│
├── Persistence
│   │   ├── DbContext
│   │   ├── Repositories
│   │   ├── Seeders
│   │   └── Migrations
│   │
│   └── Identity
│
├── Presentation
│   └── API
│       ├── Controllers
│       └── Swagger
│
└── Shared

🔐 Authorization Strategy

JWT Authentication

Role-Based Authorization

Permission-Based Authorization

Custom Authorization Policies supported
🧪 Swagger Integration

Swagger is fully configured and includes:

🔑 JWT Authentication support

📘 Clear API documentation

🧭 Organized endpoints by feature

🧪 Easy API testing
Prerequisites

.NET 9 or later

PostgreSQL (or compatible DB)

Visual Studio / VS Code
Installation Steps

Clone the repository

git clone git@github.com:Haseebullah555/DotnetCleanArchitectureTemplate.git


Update Database Connection
  -Apply Migrations
  -dotnet ef database update
Run the project
  -dotnet run
📌 Why Use This Template?

Saves weeks of setup time

Enforces clean coding standards

Ready for ERP, MIS, SaaS, and Enterprise systems

Easily extendable for:

HR Systems

ERP

CRM

MIS

Multi-Tenant Applications

🔄 Extending the Template

You can easily add:

Modules (HR, Inventory, Finance, etc.)

Multi-Tenancy

Audit Logs

Soft Deletes

Background Jobs

Caching (Redis)

🧠 Best Practices Followed

Clean Architecture

Separation of Concerns

SOLID Principles

Dependency Inversion

Secure Authentication & Authorization

🤝 Contribution

Contributions are welcome!
Feel free to fork the project, submit issues, or create pull requests.
