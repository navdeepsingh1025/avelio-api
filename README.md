# avelio-api

A full-featured RESTful API built with **ASP.NET Core** and **Entity Framework Core**, featuring JWT authentication, real-time messaging, presence tracking, and photo management with admin approval.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | ASP.NET Core Web API |
| ORM | Entity Framework Core (Code First) |
| Database | SQL Server |
| Authentication | JWT (JSON Web Tokens) |
| Real-time | SignalR |
| Photo Storage | Cloudinary |
| DTO Mapping | C# Extension Methods |
| Version Control | Git / GitHub |

---

## Features

- **JWT Auth & Role-based Authorization** — register, login, token generation, protected endpoints, admin role
- **Repository Pattern & Unit of Work** — MemberRepository, LikesRepository, MessageRepository, PhotoRepository all behind IUnitOfWork
- **Real-time Messaging** — SignalR MessageHub for send/receive, PresenceHub + PresenceTracker for online user tracking
- **Pagination, Filtering & Sorting** — MemberParams (gender, age range, orderBy), MessageParams (inbox/outbox/unread), LikesParams
- **Photo Upload & Admin Approval** — Cloudinary integration, PhotoService, admin workflow via AdminController
- **Action Filter** — LogUserActivity tracks last active time on authenticated requests
- **Global Exception Middleware** — consistent JSON error responses (ApiException) for all unhandled errors
- **Database Seeding** — UserSeedData.json with seed users loaded on startup

---

## Project Structure

```
API/
├── Controllers/         # AccountController, MembersController, MessagesController,
│                        # LikesController, AdminController, BuggyController, FallbackController
├── Data/                # AppDbContext, Repositories, UnitOfWork, Seed, Migrations
├── DTOs/                # LoginDto, RegisterDto, UserDto, MessageDto, MemberUpdateDto,
│                        # CreateMessageDto, PhotoForApprovalDto, SeedUserDto
├── Entities/            # AppUser, Member, Photo, Message, MemberLike, Group, Connection
├── Errors/              # ApiException
├── Extensions/          # AppUserExtensions, MessageExtensions, ClaimsPrincipalExtensions
├── Helpers/             # PagingParams, PaginatedResult, MemberParams, MessageParams,
│                        # LikesParams, CloudinarySettings, LogUserActivity
├── Interfaces/          # IMemberRepository, IMessageRepository, ILikesRepository,
│                        # IPhotoRepository, IPhotoService, ITokenService, IUnitOfWork
├── Middleware/          # ExceptionMiddleware
├── Services/            # TokenService, PhotoService
└── SignalR/             # MessageHub, PresenceHub, PresenceTracker
```

---

## Getting Started

### Prerequisites
- .NET SDK
- SQL Server (local or remote)
- Cloudinary account

### Setup

1. Clone the repo
   ```bash
   git clone https://github.com/navdeepsingh1025/avelio.git
   cd avelio/API
   ```

2. Add `appsettings.Development.json` (not committed — keep credentials out of source control):
   ```json
   {
     "ConnectionStrings": {
       "DefaultConnection": "your-sql-server-connection-string"
     },
     "CloudinarySettings": {
       "CloudName": "your-cloud-name",
       "ApiKey": "your-api-key",
       "ApiSecret": "your-api-secret"
     },
     "TokenKey": "your-super-secret-token-key-min-64-chars"
   }
   ```

3. Apply migrations
   ```bash
   dotnet ef database update
   ```

4. Run the API
   ```bash
   dotnet run
   ```

---

## Key API Endpoints

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/api/account/register` | Register new user | No |
| POST | `/api/account/login` | Login, receive JWT | No |
| GET | `/api/members` | Paginated + filtered member list | Yes |
| GET | `/api/members/{username}` | Member by username | Yes |
| PUT | `/api/members` | Update own profile | Yes |
| POST | `/api/photos` | Upload photo to Cloudinary | Yes |
| GET | `/api/likes` | Get likes (sent/received/mutual) | Yes |
| POST | `/api/likes/{username}` | Like/unlike a user | Yes |
| GET | `/api/messages` | Paginated messages (inbox/outbox) | Yes |
| POST | `/api/messages` | Send a message | Yes |
| GET | `/api/admin/users-with-roles` | User role management | Admin |
| GET | `/api/admin/photos-to-moderate` | Photos awaiting approval | Admin |

---

## What I Built & Learned

- Structured a production-style .NET Core API from scratch with clean architecture
- Implemented JWT auth with claims-based identity and role-based access using ASP.NET Identity
- Applied Repository Pattern and Unit of Work to keep data access decoupled and testable
- Built real-time features with two SignalR hubs — message delivery and live presence tracking
- Used C# extension methods for DTO projection (instead of AutoMapper) keeping mapping explicit and traceable
- Implemented server-side pagination with custom `PaginatedResult<T>` returned via response headers
- Built an admin approval workflow for user-uploaded photos

---

## Author

**Navdeep Singh Parmar**
[navdeepsingh1025@gmail.com](mailto:navdeepsingh1025@gmail.com) | [GitHub](https://github.com/navdeepsingh1025)
