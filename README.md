# CommBank Server — Goal Icon Support

> **Commonwealth Bank Software Engineering Job Simulation**
> A C# / ASP.NET Core and MongoDB backend for savings goals, extended so every goal can carry its own icon

[![C#](https://img.shields.io/badge/C%23-.NET%206-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/atlas)
[![xUnit](https://img.shields.io/badge/Tests-xUnit-5E2B97)](https://xunit.net/)
[![Swagger](https://img.shields.io/badge/Docs-Swagger-85EA2D?logo=swagger&logoColor=black)](https://swagger.io/)

---

## Why this change

A list of savings goals is easier to scan when each one has a visual identity. This fork of [fencer-so/CommBank-Server](https://github.com/fencer-so/commbank-server) adds the backend support for that.

## Before vs. After

| Area | Original starter | This fork |
|---|---|---|
| Goal model | No icon property | Optional `Icon` string |
| Goal data | No icon | Icon saved and returned |
| `GetForUser` test | Empty placeholder | Implemented with xUnit |

**Highlights**
- **Small, focused change:** existing controllers, services and routes are untouched
- **Backward compatible:** goals without an icon return `"icon": null`
- **Test added:** covers the `GetForUser` controller action

---

## Architecture

```
      React Web App / Postman
                 │  HTTP + JSON
                 ▼
          GoalController
                 │
                 ▼
           GoalsService
                 │
                 ▼
     MongoDB Atlas (CommBank.Goals)
```

---

## What changed

### Goal model (`CommBank-Server/Models/Goal.cs`)

```csharp
public string? Icon { get; set; }
```

### Unit test (`CommBank.Tests/GoalControllerTests.cs`)

`GetForUser` checks that the controller returns a result, with the expected number of goals, each carrying the expected user ID.

> The test uses an in-memory fake service, so it does not test the database's filtering by user.

---

## Goal API

| Method | Route | Purpose |
|---|---|---|
| GET | `/api/Goal` | List all goals |
| GET | `/api/Goal/{id}` | Get one goal |
| GET | `/api/Goal/User/{id}` | List a user's goals |
| POST | `/api/Goal` | Create a goal |
| PUT | `/api/Goal/{id}` | Replace a goal (send the full object) |
| DELETE | `/api/Goal/{id}` | Delete a goal |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | C# |
| Framework | ASP.NET Core (`net6.0`, out of support) |
| Database | MongoDB Atlas |
| Testing | xUnit |
| API tools | Postman, Swagger |

---

## Setup

**Prerequisites:** .NET SDK with the .NET 6 runtime, and a MongoDB database.

```bash
git clone https://github.com/maddy8420/CommBank-Server.git
cd CommBank-Server
```

Add your connection string to `CommBank-Server/Secrets.json` (never commit real credentials):

```json
{
  "ConnectionStrings": {
    "CommBank": "<your-connection-string>"
  }
}
```

Create a `CommBank` database with the collections `Accounts`, `Goals`, `Tags`, `Transactions` and `Users`, using the [sample data](https://github.com/fencer-so/commbank-program/tree/master/data).

```bash
dotnet test CommBank.Tests   # run tests
cd CommBank-Server
dotnet run                   # start the API
```

---

## Skills Gained

Skills practised across the whole job simulation. The frontend work is in [commbank-web](https://github.com/maddy8420/CommBank-Web).

**Backend**

![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white) ![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white) ![xUnit](https://img.shields.io/badge/xUnit-5E2B97?style=for-the-badge&logo=dotnet&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) ![Redux](https://img.shields.io/badge/Redux-764ABC?style=for-the-badge&logo=redux&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![npm](https://img.shields.io/badge/npm-CB3837?style=for-the-badge&logo=npm&logoColor=white)

**Tools**

![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

## Certificate of Completion

This work was completed as part of the Commonwealth Bank Software Engineering job simulation.

![Certificate of completion](certificate.png)

---

## Author

**Madhu Sudhan**  
Email: madhusudan0804.03@gmail.com  
[GitHub](https://github.com/maddy8420) · [LinkedIn](https://www.linkedin.com/in/madhu-sudhan-c-304636378/)
