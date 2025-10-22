
# 📘 Subscription Management API

This project is a simple **C# .NET Web API** for managing service subscriptions with **token-based authentication**, built using **Clean Architecture** principles.

It includes:

- 🔐 Login to get token (valid for configurable hours)
- 📱 Subscribe / Unsubscribe users
- ✅ Check subscription status
- 🧾 MySQL persistence (EF Core)
- 🧰 Request validation using **FluentValidation**
- ⚙️ Rate limiting using **ASP.NET Core Rate Limiter**
- 🔄 JSON-only communication

---

## 🧩 Features

### Authentication
- Login with `service_id` and `password`.
- Returns a persistent **token** (does not change until expired).
- Token validity period is configurable in `appsettings.json`.

### Subscription Flow
- **Subscribe:** adds a new subscriber or returns a conflict if already subscribed.
- **Unsubscribe:** removes subscriber or returns a not-found error if not subscribed.
- **Check Status:** shows subscription status and timestamps.

---

## 🏗️ Architecture Overview

```

- **Domain**: Core entities like `Service`, `TokenRecord`, `Subscriber`
- **Application**: DTOs, validation, and core business logic
- **Infrastructure**: EF Core database access and repository implementations
- **Api**: Entry point exposing REST endpoints

---

## ⚙️ Requirements

- **.NET 9 **
- **MySQL Server**
- Visual Studio 2022
- NuGet Packages:
  - `Pomelo.EntityFrameworkCore.MySql`
  - `Microsoft.EntityFrameworkCore.Design`
  - `FluentValidation.AspNetCore`
  - `Microsoft.AspNetCore.RateLimiting`

---

## 🗄️ Database Schema (MySQL)

```sql
CREATE DATABASE MyServiceDb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE MyServiceDb;

CREATE TABLE services (
  id INT AUTO_INCREMENT PRIMARY KEY,
  service_id VARCHAR(100) NOT NULL UNIQUE,
  password_hash VARCHAR(255) NOT NULL,
  display_name VARCHAR(255),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE tokens (
  id INT AUTO_INCREMENT PRIMARY KEY,
  service_id VARCHAR(100) NOT NULL,
  token_value VARCHAR(191) NOT NULL UNIQUE, -- changed to 191
  expires_at DATETIME NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT fk_tokens_service FOREIGN KEY (service_id) REFERENCES services(service_id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE subscribers (
  id INT AUTO_INCREMENT PRIMARY KEY,
  service_id VARCHAR(100) NOT NULL,
  phone_number VARCHAR(50) NOT NULL,
  subscribed_at DATETIME,
  unsubscribed_at DATETIME NULL,
  is_subscribed TINYINT(1) DEFAULT 0,
  subscription_id VARCHAR(100) NULL,
  CONSTRAINT fk_subscribers_service FOREIGN KEY (service_id) REFERENCES services(service_id) ON DELETE CASCADE,
  UNIQUE KEY ux_service_phone (service_id, phone_number)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

````

---

## ⚡ Configuration (`appsettings.json`)

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Port=8070;Database=MyServiceDb;User=root;Password=YourPassword;"
  },
  "TokenSettings": {
    "TokenLifetimeHours": 6
  },
  "RateLimiting": {
    "PermitPerMinute": 60
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information"
    }
  }
}
```

---

## 🚀 Setup Guide (Visual Studio)

1. **Create a new project**

   * Type: *ASP.NET Core Web API*
   * Name: `SubscriptionService.Api`
   * Framework: .NET 9

2. **Install dependencies**

   ```bash
   Install-Package Pomelo.EntityFrameworkCore.MySql
   Install-Package Microsoft.EntityFrameworkCore.Design
   Install-Package FluentValidation.AspNetCore
   Install-Package Microsoft.AspNetCore.RateLimiting
   ```

3.  **Apply database migrations**

   ```bash
   Update-Database -Context AppDbContext
   ```

4. **Seed a Service**

   ```sql
   INSERT INTO services (serviceid, passwordhash, displayname, createdat)
VALUES ('svc-123', 'm4dppKdClZotApjDb7cGI/LfrNqENiN98I2N/Vs3N0w=', 'Demo Service', NOW());

   ```


5. **Run**

   * Press **F5** or run `dotnet run`.
   * Open Swagger UI: https://localhost:7087/swagger

---

## 🧪 API Endpoints

### 1️⃣ Login

**POST** `/api/subscription/login`

```json
{
  "serviceId": "svc-123",
  "password": "pass123"
}
```

✅ **Response 200**

```json
{
  "token": "a1b2c3d4...",
  "expiresAt": "2025-10-20T20:00:00Z"
}
```

❌ **Response 401**

```json
{ "error": "Invalid service id or password" }
```

---

### 2️⃣ Subscribe

**POST** `/api/subscription/subscribe`

```json
{
  "serviceId": "svc-123",
  "tokenId": "a1b2c3d4...",
  "phoneNumber": "+2348012345678"
}
```

✅ **Response 200**

```json
{
  "subscriptionId": "b71c7f...",
  "status": "Subscribed"
}
```

⚠️ **Response 409**

```json
{
  "message": "User is already subscribed",
  "subscriptionId": "b71c7f..."
}
```

---

### 3️⃣ Unsubscribe

**POST** `/api/subscription/unsubscribe`

```json
{
  "serviceId": "svc-123",
  "tokenId": "a1b2c3d4...",
  "phoneNumber": "+2348012345678"
}
```

✅ **Response 200**

```json
{ "status": "Unsubscribed" }
```

❌ **Response 404**

```json
{ "message": "User is not subscribed" }
```

---

### 4️⃣ Check Status

**POST** `/api/subscription/status`

```json
{
  "serviceId": "svc-123",
  "tokenId": "a1b2c3d4...",
  "phoneNumber": "+2348012345678"
}
```

✅ **Response 200**

```json
{
  "phoneNumber": "+2348012345678",
  "isSubscribed": true,
  "subscribedAt": "2025-10-20T18:00:00Z",
  "unsubscribedAt": null,
  "status": "Subscribed"
}
```

❌ **Response 404**

```json
{ "message": "User not found" }
```

---

## 🧰 Validation Rules (FluentValidation)

| Request              | Required Fields                       | Extra Rules           |
| -------------------- | ------------------------------------- | --------------------- |
| `LoginRequest`       | `serviceId`, `password`               | Password min length 4 |
| `SubscribeRequest`   | `serviceId`, `tokenId`, `phoneNumber` | Valid phone format    |
| `UnsubscribeRequest` | `serviceId`, `tokenId`, `phoneNumber` | Valid phone format    |
| `StatusRequest`      | `serviceId`, `tokenId`, `phoneNumber` | Valid phone format    |

All validation failures return `400 Bad Request` with JSON error details.

---

## 🚦 Rate Limiting

Configured via ASP.NET Core built-in rate limiter.

* Default: **60 requests/minute per IP**
* Modify in `appsettings.json` under `RateLimiting.PermitPerMinute`

When exceeded, the API returns:

```json
HTTP/1.1 429 Too Many Requests
```

---

## 🔐 Token Rules

* Each service gets **one active token** until expiry.
* Token expires after `TokenLifetimeHours` (configurable).
* Token must be included with every request (Subscribe, Unsubscribe, Status).

If invalid or expired:

```json
HTTP/1.1 401 Unauthorized
{
  "error": "Wrong or expired token id"
}
```

---

## 🧱 Response Codes Summary

| Scenario               | HTTP Code          | Description               |
| ---------------------- | ------------------ | ------------------------- |
| Login successful       | `200 OK`           | Token returned            |
| Invalid credentials    | `401 Unauthorized` | Wrong service/password    |
| Token invalid/expired  | `401 Unauthorized` | Wrong or expired token    |
| Subscribe successful   | `200 OK`           | Subscription created      |
| Already subscribed     | `409 Conflict`     | Duplicate subscription    |
| Unsubscribe successful | `200 OK`           | Successfully unsubscribed |
| Not subscribed         | `404 Not Found`    | User not subscribed       |
| Status found           | `200 OK`           | Subscription status       |
| Status not found       | `404 Not Found`    | No record for user        |


---

## Prepare by 
	Adeola Oluwafemi
```
