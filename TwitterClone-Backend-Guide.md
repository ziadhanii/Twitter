# Twitter Clone - .NET Backend with Clean Architecture

## Complete Implementation Guide (Without CQRS)

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Technology Stack](#2-technology-stack)
3. [Solution Structure](#3-solution-structure)
4. [Layer Details](#4-layer-details)
5. [Domain Layer Implementation](#5-domain-layer-implementation)
6. [Application Layer Implementation](#6-application-layer-implementation)
7. [Infrastructure Layer Implementation](#7-infrastructure-layer-implementation)
8. [Presentation Layer Implementation](#8-presentation-layer-implementation)
9. [Database Design](#9-database-design)
10. [Authentication & Authorization](#10-authentication--authorization)
11. [API Endpoints](#11-api-endpoints)
12. [Error Handling](#12-error-handling)
13. [Validation](#13-validation)
14. [Logging & Monitoring](#14-logging--monitoring)
15. [Testing Strategy](#15-testing-strategy)
16. [Deployment](#16-deployment)

---

## 1. Project Overview

### 1.1 What We're Building

A Twitter-like social media backend API with the following features:

- User registration and authentication
- Tweet creation, editing, and deletion
- Like/Unlike tweets
- Retweet functionality
- Follow/Unfollow users
- User timeline (feed)
- User profile management
- Search functionality
- Notifications
- Direct Messages

### 1.2 Clean Architecture Principles

- **Independence of Frameworks**: The architecture doesn't depend on libraries
- **Testability**: Business rules can be tested without UI, database, or external elements
- **Independence of UI**: The UI can change easily without changing the rest of the system
- **Independence of Database**: Business rules are not bound to the database
- **Independence of External Agencies**: Business rules don't know anything about the outside world

---

## 2. Technology Stack

### 2.1 Core Technologies

| Component | Technology |
|-----------|------------|
| Framework | .NET 8 |
| Language | C# 12 |
| API | ASP.NET Core Web API |
| ORM | Entity Framework Core 8 |
| Database | SQL Server / PostgreSQL |
| Caching | Redis |
| Authentication | JWT Bearer Tokens |
| Documentation | Swagger/OpenAPI |

### 2.2 NuGet Packages to Install

#### Domain Layer

```
- None (Keep it clean)
```

#### Application Layer

```
- AutoMapper
- FluentValidation
- Microsoft.Extensions.DependencyInjection.Abstractions
```

#### Infrastructure Layer

```
- Microsoft.EntityFrameworkCore
- Microsoft.EntityFrameworkCore.SqlServer (or Npgsql.EntityFrameworkCore.PostgreSQL)
- Microsoft.EntityFrameworkCore.Tools
- Microsoft.AspNetCore.Identity.EntityFrameworkCore
- Microsoft.AspNetCore.Authentication.JwtBearer
- StackExchange.Redis
- Serilog
- Serilog.Sinks.Console
- Serilog.Sinks.File
```

#### Presentation Layer (API)

```
- Swashbuckle.AspNetCore
- Microsoft.AspNetCore.Mvc.Versioning
- AspNetCoreRateLimit
```

#### Testing

```
- xUnit
- Moq
- FluentAssertions
- Microsoft.EntityFrameworkCore.InMemory
```

---

## 3. Solution Structure

### 3.1 Create Solution and Projects

```
Step 1: Create Solution
> dotnet new sln -n TwitterClone

Step 2: Create Projects
> dotnet new classlib -n TwitterClone.Domain -o src/TwitterClone.Domain
> dotnet new classlib -n TwitterClone.Application -o src/TwitterClone.Application
> dotnet new classlib -n TwitterClone.Infrastructure -o src/TwitterClone.Infrastructure
> dotnet new webapi -n TwitterClone.API -o src/TwitterClone.API

Step 3: Create Test Projects
> dotnet new xunit -n TwitterClone.Domain.Tests -o tests/TwitterClone.Domain.Tests
> dotnet new xunit -n TwitterClone.Application.Tests -o tests/TwitterClone.Application.Tests
> dotnet new xunit -n TwitterClone.Infrastructure.Tests -o tests/TwitterClone.Infrastructure.Tests
> dotnet new xunit -n TwitterClone.API.Tests -o tests/TwitterClone.API.Tests

Step 4: Add Projects to Solution
> dotnet sln add src/TwitterClone.Domain/TwitterClone.Domain.csproj
> dotnet sln add src/TwitterClone.Application/TwitterClone.Application.csproj
> dotnet sln add src/TwitterClone.Infrastructure/TwitterClone.Infrastructure.csproj
> dotnet sln add src/TwitterClone.API/TwitterClone.API.csproj
> dotnet sln add tests/TwitterClone.Domain.Tests/TwitterClone.Domain.Tests.csproj
> dotnet sln add tests/TwitterClone.Application.Tests/TwitterClone.Application.Tests.csproj
> dotnet sln add tests/TwitterClone.Infrastructure.Tests/TwitterClone.Infrastructure.Tests.csproj
> dotnet sln add tests/TwitterClone.API.Tests/TwitterClone.API.Tests.csproj

Step 5: Add Project References
> dotnet add src/TwitterClone.Application reference src/TwitterClone.Domain
> dotnet add src/TwitterClone.Infrastructure reference src/TwitterClone.Application
> dotnet add src/TwitterClone.API reference src/TwitterClone.Infrastructure
> dotnet add src/TwitterClone.API reference src/TwitterClone.Application
```

### 3.2 Folder Structure

```
TwitterClone/
├── src/
│   ├── TwitterClone.Domain/
│   │   ├── Entities/
│   │   │   ├── User.cs
│   │   │   ├── Tweet.cs
│   │   │   ├── Like.cs
│   │   │   ├── Retweet.cs
│   │   │   ├── Follow.cs
│   │   │   ├── Notification.cs
│   │   │   ├── DirectMessage.cs
│   │   │   ├── Hashtag.cs
│   │   │   └── Media.cs
│   │   ├── Enums/
│   │   │   ├── NotificationType.cs
│   │   │   ├── MediaType.cs
│   │   │   └── TweetType.cs
│   │   ├── ValueObjects/
│   │   │   ├── Email.cs
│   │   │   ├── Username.cs
│   │   │   └── TweetContent.cs
│   │   ├── Common/
│   │   │   ├── BaseEntity.cs
│   │   │   ├── AuditableEntity.cs
│   │   │   └── ISoftDelete.cs
│   │   ├── Exceptions/
│   │   │   ├── DomainException.cs
│   │   │   └── ValidationException.cs
│   │   └── Events/
│   │       ├── IDomainEvent.cs
│   │       ├── TweetCreatedEvent.cs
│   │       └── UserFollowedEvent.cs
│   │
│   ├── TwitterClone.Application/
│   │   ├── Common/
│   │   │   ├── Interfaces/
│   │   │   │   ├── IApplicationDbContext.cs
│   │   │   │   ├── ICurrentUserService.cs
│   │   │   │   ├── IDateTimeService.cs
│   │   │   │   ├── IEmailService.cs
│   │   │   │   ├── ITokenService.cs
│   │   │   │   ├── ICacheService.cs
│   │   │   │   └── IFileStorageService.cs
│   │   │   ├── Behaviours/
│   │   │   │   ├── ValidationBehaviour.cs
│   │   │   │   └── LoggingBehaviour.cs
│   │   │   ├── Mappings/
│   │   │   │   ├── IMapFrom.cs
│   │   │   │   └── MappingProfile.cs
│   │   │   ├── Models/
│   │   │   │   ├── Result.cs
│   │   │   │   ├── PaginatedList.cs
│   │   │   │   └── PagedRequest.cs
│   │   │   └── Exceptions/
│   │   │       ├── ApplicationException.cs
│   │   │       ├── NotFoundException.cs
│   │   │       ├── UnauthorizedException.cs
│   │   │       └── ForbiddenException.cs
│   │   ├── Repositories/
│   │   │   ├── IRepository.cs
│   │   │   ├── IUserRepository.cs
│   │   │   ├── ITweetRepository.cs
│   │   │   ├── IFollowRepository.cs
│   │   │   ├── ILikeRepository.cs
│   │   │   ├── INotificationRepository.cs
│   │   │   └── IUnitOfWork.cs
│   │   ├── Services/
│   │   │   ├── Interfaces/
│   │   │   │   ├── IAuthService.cs
│   │   │   │   ├── IUserService.cs
│   │   │   │   ├── ITweetService.cs
│   │   │   │   ├── IFollowService.cs
│   │   │   │   ├── ILikeService.cs
│   │   │   │   ├── IRetweetService.cs
│   │   │   │   ├── ITimelineService.cs
│   │   │   │   ├── ISearchService.cs
│   │   │   │   ├── INotificationService.cs
│   │   │   │   └── IDirectMessageService.cs
│   │   │   └── Implementations/
│   │   │       ├── AuthService.cs
│   │   │       ├── UserService.cs
│   │   │       ├── TweetService.cs
│   │   │       ├── FollowService.cs
│   │   │       ├── LikeService.cs
│   │   │       ├── RetweetService.cs
│   │   │       ├── TimelineService.cs
│   │   │       ├── SearchService.cs
│   │   │       ├── NotificationService.cs
│   │   │       └── DirectMessageService.cs
│   │   ├── DTOs/
│   │   │   ├── Auth/
│   │   │   │   ├── LoginRequest.cs
│   │   │   │   ├── RegisterRequest.cs
│   │   │   │   ├── AuthResponse.cs
│   │   │   │   ├── RefreshTokenRequest.cs
│   │   │   │   └── ChangePasswordRequest.cs
│   │   │   ├── User/
│   │   │   │   ├── UserDto.cs
│   │   │   │   ├── UserProfileDto.cs
│   │   │   │   ├── UpdateProfileRequest.cs
│   │   │   │   └── UserSummaryDto.cs
│   │   │   ├── Tweet/
│   │   │   │   ├── TweetDto.cs
│   │   │   │   ├── CreateTweetRequest.cs
│   │   │   │   ├── UpdateTweetRequest.cs
│   │   │   │   └── TweetDetailsDto.cs
│   │   │   ├── Follow/
│   │   │   │   ├── FollowerDto.cs
│   │   │   │   └── FollowingDto.cs
│   │   │   ├── Notification/
│   │   │   │   └── NotificationDto.cs
│   │   │   └── DirectMessage/
│   │   │       ├── MessageDto.cs
│   │   │       ├── ConversationDto.cs
│   │   │       └── SendMessageRequest.cs
│   │   ├── Validators/
│   │   │   ├── Auth/
│   │   │   │   ├── LoginRequestValidator.cs
│   │   │   │   └── RegisterRequestValidator.cs
│   │   │   ├── Tweet/
│   │   │   │   ├── CreateTweetRequestValidator.cs
│   │   │   │   └── UpdateTweetRequestValidator.cs
│   │   │   └── User/
│   │   │       └── UpdateProfileRequestValidator.cs
│   │   └── DependencyInjection.cs
│   │
│   ├── TwitterClone.Infrastructure/
│   │   ├── Data/
│   │   │   ├── ApplicationDbContext.cs
│   │   │   ├── Configurations/
│   │   │   │   ├── UserConfiguration.cs
│   │   │   │   ├── TweetConfiguration.cs
│   │   │   │   ├── LikeConfiguration.cs
│   │   │   │   ├── FollowConfiguration.cs
│   │   │   │   ├── RetweetConfiguration.cs
│   │   │   │   ├── NotificationConfiguration.cs
│   │   │   │   ├── DirectMessageConfiguration.cs
│   │   │   │   └── HashtagConfiguration.cs
│   │   │   ├── Migrations/
│   │   │   └── Seeders/
│   │   │       └── DataSeeder.cs
│   │   ├── Repositories/
│   │   │   ├── Repository.cs
│   │   │   ├── UserRepository.cs
│   │   │   ├── TweetRepository.cs
│   │   │   ├── FollowRepository.cs
│   │   │   ├── LikeRepository.cs
│   │   │   ├── NotificationRepository.cs
│   │   │   └── UnitOfWork.cs
│   │   ├── Services/
│   │   │   ├── DateTimeService.cs
│   │   │   ├── TokenService.cs
│   │   │   ├── CurrentUserService.cs
│   │   │   ├── EmailService.cs
│   │   │   ├── CacheService.cs
│   │   │   └── FileStorageService.cs
│   │   ├── Identity/
│   │   │   ├── ApplicationUser.cs
│   │   │   └── IdentityService.cs
│   │   └── DependencyInjection.cs
│   │
│   └── TwitterClone.API/
│       ├── Controllers/
│       │   ├── BaseApiController.cs
│       │   ├── AuthController.cs
│       │   ├── UsersController.cs
│       │   ├── TweetsController.cs
│       │   ├── FollowsController.cs
│       │   ├── LikesController.cs
│       │   ├── RetweetsController.cs
│       │   ├── TimelineController.cs
│       │   ├── SearchController.cs
│       │   ├── NotificationsController.cs
│       │   └── DirectMessagesController.cs
│       ├── Filters/
│       │   └── ApiExceptionFilterAttribute.cs
│       ├── Middleware/
│       │   ├── ExceptionHandlingMiddleware.cs
│       │   └── RequestLoggingMiddleware.cs
│       ├── Extensions/
│       │   └── ServiceExtensions.cs
│       ├── appsettings.json
│       ├── appsettings.Development.json
│       └── Program.cs
│
└── tests/
    ├── TwitterClone.Domain.Tests/
    ├── TwitterClone.Application.Tests/
    ├── TwitterClone.Infrastructure.Tests/
    └── TwitterClone.API.Tests/
```

---

## 4. Layer Details

### 4.1 Domain Layer (Innermost)

**Purpose**: Contains enterprise business rules and entities

**Contains**:

- Entities (Business Objects)
- Value Objects
- Enumerations
- Domain Events
- Domain Exceptions
- Business Logic/Rules

**Dependencies**: None (This layer has no dependencies on other layers)

**Rules**:

- No references to other projects
- No framework dependencies (no EF Core, no ASP.NET)
- Rich domain models with behavior
- Validation logic within entities

### 4.2 Application Layer

**Purpose**: Contains application business rules and orchestration

**Contains**:

- Service Interfaces & Implementations
- DTOs (Data Transfer Objects)
- Validators
- Repository Interfaces
- Common Interfaces (ICurrentUserService, etc.)
- Mapping Profiles
- Application Exceptions

**Dependencies**: Domain Layer only

**Rules**:

- Defines interfaces that will be implemented by outer layers
- Contains all application logic
- No direct database access
- Services orchestrate domain entities

### 4.3 Infrastructure Layer

**Purpose**: Contains implementations for external concerns

**Contains**:

- Database Context (EF Core)
- Repository Implementations
- External Service Implementations
- Identity Implementation
- Caching Implementation
- Email/SMS Services
- File Storage Services

**Dependencies**: Application Layer (and transitively Domain Layer)

**Rules**:

- Implements interfaces defined in Application layer
- Contains all EF Core configurations
- Handles external service integrations

### 4.4 Presentation Layer (API)

**Purpose**: Entry point for the application

**Contains**:

- Controllers
- Middleware
- Filters
- API Configuration
- Swagger Configuration

**Dependencies**: Application Layer, Infrastructure Layer

**Rules**:

- Thin controllers (delegate to services)
- Handle HTTP concerns only
- Configure dependency injection

---

## 5. Domain Layer Implementation

### 5.1 Base Classes

#### Step 1: Create BaseEntity.cs

- Add `Id` property (Guid)
- Add domain events collection
- Add methods to add/remove/clear domain events

#### Step 2: Create AuditableEntity.cs

- Inherit from BaseEntity
- Add `CreatedAt` (DateTime)
- Add `CreatedBy` (string)
- Add `LastModifiedAt` (DateTime?)
- Add `LastModifiedBy` (string?)

#### Step 3: Create ISoftDelete.cs Interface

- Add `IsDeleted` property (bool)
- Add `DeletedAt` property (DateTime?)
- Add `DeletedBy` property (string?)

### 5.2 Entities

#### Step 4: Create User Entity

Properties:

- Id (Guid)
- Username (string, unique, 4-15 characters)
- Email (string, unique)
- DisplayName (string, max 50 characters)
- Bio (string, max 160 characters)
- ProfileImageUrl (string)
- HeaderImageUrl (string)
- Location (string, max 30 characters)
- Website (string)
- DateOfBirth (DateTime?)
- IsVerified (bool)
- IsPrivate (bool)
- FollowersCount (int)
- FollowingCount (int)
- TweetsCount (int)
- CreatedAt (DateTime)

Navigation Properties:

- Tweets (ICollection<Tweet>)
- Likes (ICollection<Like>)
- Followers (ICollection<Follow>)
- Following (ICollection<Follow>)
- Notifications (ICollection<Notification>)
- SentMessages (ICollection<DirectMessage>)
- ReceivedMessages (ICollection<DirectMessage>)

#### Step 5: Create Tweet Entity

Properties:

- Id (Guid)
- Content (string, max 280 characters)
- UserId (Guid)
- ParentTweetId (Guid?) - for replies
- QuotedTweetId (Guid?) - for quote tweets
- TweetType (enum: Original, Reply, QuoteTweet)
- LikesCount (int)
- RetweetsCount (int)
- RepliesCount (int)
- QuotesCount (int)
- ViewsCount (int)
- IsDeleted (bool)
- CreatedAt (DateTime)
- UpdatedAt (DateTime?)

Navigation Properties:

- User (User)
- ParentTweet (Tweet)
- QuotedTweet (Tweet)
- Replies (ICollection<Tweet>)
- Likes (ICollection<Like>)
- Retweets (ICollection<Retweet>)
- Hashtags (ICollection<Hashtag>)
- Media (ICollection<Media>)

#### Step 6: Create Like Entity

Properties:

- Id (Guid)
- UserId (Guid)
- TweetId (Guid)
- CreatedAt (DateTime)

Navigation Properties:

- User (User)
- Tweet (Tweet)

#### Step 7: Create Retweet Entity

Properties:

- Id (Guid)
- UserId (Guid)
- TweetId (Guid)
- CreatedAt (DateTime)

Navigation Properties:

- User (User)
- Tweet (Tweet)

#### Step 8: Create Follow Entity

Properties:

- Id (Guid)
- FollowerId (Guid) - User who follows
- FollowingId (Guid) - User being followed
- CreatedAt (DateTime)

Navigation Properties:

- Follower (User)
- Following (User)

#### Step 9: Create Notification Entity

Properties:

- Id (Guid)
- UserId (Guid) - Recipient
- ActorId (Guid) - User who triggered
- Type (enum: Like, Retweet, Follow, Reply, Mention, Quote)
- TweetId (Guid?) - Related tweet if applicable
- IsRead (bool)
- CreatedAt (DateTime)

Navigation Properties:

- User (User)
- Actor (User)
- Tweet (Tweet)

#### Step 10: Create DirectMessage Entity

Properties:

- Id (Guid)
- SenderId (Guid)
- ReceiverId (Guid)
- Content (string, max 1000 characters)
- IsRead (bool)
- ReadAt (DateTime?)
- CreatedAt (DateTime)

Navigation Properties:

- Sender (User)
- Receiver (User)

#### Step 11: Create Hashtag Entity

Properties:

- Id (Guid)
- Tag (string)
- TweetCount (int)
- CreatedAt (DateTime)

Navigation Properties:

- Tweets (ICollection<Tweet>)

#### Step 12: Create Media Entity

Properties:

- Id (Guid)
- TweetId (Guid)
- Url (string)
- Type (enum: Image, Video, Gif)
- Width (int)
- Height (int)
- CreatedAt (DateTime)

Navigation Properties:

- Tweet (Tweet)

### 5.3 Enums

#### Step 13: Create Enumerations

```
NotificationType: Like, Retweet, Follow, Reply, Mention, Quote
MediaType: Image, Video, Gif
TweetType: Original, Reply, QuoteTweet
```

### 5.4 Value Objects

#### Step 14: Create Value Objects

- **Email**: Validate email format, immutable
- **Username**: Validate length (4-15), allowed characters, immutable
- **TweetContent**: Validate length (max 280), extract hashtags/mentions

### 5.5 Domain Events

#### Step 15: Create Domain Events

- TweetCreatedEvent
- TweetLikedEvent
- TweetRetweetedEvent
- UserFollowedEvent
- UserMentionedEvent
- DirectMessageSentEvent

---

## 6. Application Layer Implementation

### 6.1 Common Interfaces

#### Step 16: Create IApplicationDbContext

- Define DbSet properties for each entity
- Define SaveChangesAsync method

#### Step 17: Create ICurrentUserService

- UserId property (Guid?)
- IsAuthenticated property (bool)

#### Step 18: Create IDateTimeService

- Now property (DateTime)
- UtcNow property (DateTime)

#### Step 19: Create ITokenService

- GenerateAccessToken(User user)
- GenerateRefreshToken()
- ValidateToken(string token)
- GetPrincipalFromExpiredToken(string token)

#### Step 20: Create ICacheService

- GetAsync<T>(string key)
- SetAsync<T>(string key, T value, TimeSpan? expiry)
- RemoveAsync(string key)
- ExistsAsync(string key)

#### Step 21: Create IEmailService

- SendEmailAsync(string to, string subject, string body)
- SendWelcomeEmailAsync(string to, string username)
- SendPasswordResetEmailAsync(string to, string token)

#### Step 22: Create IFileStorageService

- UploadAsync(Stream file, string fileName, string contentType)
- DeleteAsync(string fileUrl)
- GetUrlAsync(string fileName)

### 6.2 Repository Interfaces

#### Step 23: Create IRepository<T> (Generic)

- GetByIdAsync(Guid id)
- GetAllAsync()
- AddAsync(T entity)
- Update(T entity)
- Delete(T entity)
- FindAsync(Expression<Func<T, bool>> predicate)

#### Step 24: Create IUserRepository

- GetByUsernameAsync(string username)
- GetByEmailAsync(string email)
- GetFollowersAsync(Guid userId, int page, int pageSize)
- GetFollowingAsync(Guid userId, int page, int pageSize)
- SearchUsersAsync(string query, int page, int pageSize)
- UsernameExistsAsync(string username)
- EmailExistsAsync(string email)

#### Step 25: Create ITweetRepository

- GetUserTweetsAsync(Guid userId, int page, int pageSize)
- GetTimelineAsync(Guid userId, int page, int pageSize)
- GetTweetWithDetailsAsync(Guid tweetId)
- GetRepliesAsync(Guid tweetId, int page, int pageSize)
- SearchTweetsAsync(string query, int page, int pageSize)
- GetTrendingHashtagsAsync(int count)

#### Step 26: Create IFollowRepository

- IsFollowingAsync(Guid followerId, Guid followingId)
- GetMutualFollowersAsync(Guid userId1, Guid userId2)

#### Step 27: Create ILikeRepository

- HasLikedAsync(Guid userId, Guid tweetId)
- GetLikedTweetsAsync(Guid userId, int page, int pageSize)

#### Step 28: Create INotificationRepository

- GetUserNotificationsAsync(Guid userId, int page, int pageSize)
- GetUnreadCountAsync(Guid userId)
- MarkAllAsReadAsync(Guid userId)

#### Step 29: Create IUnitOfWork

- UserRepository property
- TweetRepository property
- FollowRepository property
- LikeRepository property
- NotificationRepository property
- SaveChangesAsync()
- BeginTransactionAsync()
- CommitAsync()
- RollbackAsync()

### 6.3 DTOs (Data Transfer Objects)

#### Step 30: Create Auth DTOs

- **LoginRequest**: Email/Username, Password
- **RegisterRequest**: Username, Email, Password, DisplayName
- **AuthResponse**: AccessToken, RefreshToken, ExpiresAt, User
- **RefreshTokenRequest**: AccessToken, RefreshToken
- **ChangePasswordRequest**: CurrentPassword, NewPassword

#### Step 31: Create User DTOs

- **UserDto**: Id, Username, DisplayName, ProfileImageUrl, IsVerified
- **UserProfileDto**: All user details + IsFollowing, IsFollowedBy
- **UpdateProfileRequest**: DisplayName, Bio, Location, Website, DateOfBirth
- **UserSummaryDto**: Id, Username, DisplayName, ProfileImageUrl

#### Step 32: Create Tweet DTOs

- **TweetDto**: Id, Content, User, LikesCount, RetweetsCount, RepliesCount, IsLiked, IsRetweeted, CreatedAt, Media
- **CreateTweetRequest**: Content, ParentTweetId, QuotedTweetId, MediaIds
- **UpdateTweetRequest**: Content
- **TweetDetailsDto**: TweetDto + ParentTweet, QuotedTweet

#### Step 33: Create Other DTOs

- **FollowerDto**: UserSummaryDto + FollowedAt, IsFollowingBack
- **NotificationDto**: Id, Type, Actor, Tweet, IsRead, CreatedAt
- **MessageDto**: Id, Content, Sender, IsRead, CreatedAt
- **ConversationDto**: User, LastMessage, UnreadCount
- **SendMessageRequest**: ReceiverId, Content

### 6.4 Validators

#### Step 34: Create Validators using FluentValidation

- **LoginRequestValidator**: Email/Username required, Password required
- **RegisterRequestValidator**: Username (4-15 chars, alphanumeric), Email (valid format), Password (8+ chars, complexity rules)
- **CreateTweetRequestValidator**: Content (1-280 chars)
- **UpdateProfileRequestValidator**: DisplayName (max 50), Bio (max 160), Location (max 30)

### 6.5 Service Interfaces

#### Step 35: Create IAuthService

- RegisterAsync(RegisterRequest request)
- LoginAsync(LoginRequest request)
- RefreshTokenAsync(RefreshTokenRequest request)
- LogoutAsync()
- ChangePasswordAsync(ChangePasswordRequest request)
- ForgotPasswordAsync(string email)
- ResetPasswordAsync(string token, string newPassword)

#### Step 36: Create IUserService

- GetByIdAsync(Guid userId)
- GetByUsernameAsync(string username)
- GetProfileAsync(Guid userId, Guid? currentUserId)
- UpdateProfileAsync(Guid userId, UpdateProfileRequest request)
- UpdateProfileImageAsync(Guid userId, Stream image)
- UpdateHeaderImageAsync(Guid userId, Stream image)
- SearchUsersAsync(string query, int page, int pageSize)
- GetSuggestedUsersAsync(Guid userId, int count)

#### Step 37: Create ITweetService

- CreateAsync(Guid userId, CreateTweetRequest request)
- GetByIdAsync(Guid tweetId, Guid? currentUserId)
- UpdateAsync(Guid userId, Guid tweetId, UpdateTweetRequest request)
- DeleteAsync(Guid userId, Guid tweetId)
- GetUserTweetsAsync(Guid userId, int page, int pageSize, Guid? currentUserId)
- GetRepliesAsync(Guid tweetId, int page, int pageSize, Guid? currentUserId)

#### Step 38: Create IFollowService

- FollowAsync(Guid followerId, Guid followingId)
- UnfollowAsync(Guid followerId, Guid followingId)
- GetFollowersAsync(Guid userId, int page, int pageSize, Guid? currentUserId)
- GetFollowingAsync(Guid userId, int page, int pageSize, Guid? currentUserId)
- IsFollowingAsync(Guid followerId, Guid followingId)

#### Step 39: Create ILikeService

- LikeAsync(Guid userId, Guid tweetId)
- UnlikeAsync(Guid userId, Guid tweetId)
- GetLikedTweetsAsync(Guid userId, int page, int pageSize, Guid? currentUserId)
- GetUsersWhoLikedAsync(Guid tweetId, int page, int pageSize)

#### Step 40: Create IRetweetService

- RetweetAsync(Guid userId, Guid tweetId)
- UndoRetweetAsync(Guid userId, Guid tweetId)
- GetUsersWhoRetweetedAsync(Guid tweetId, int page, int pageSize)

#### Step 41: Create ITimelineService

- GetHomeTimelineAsync(Guid userId, int page, int pageSize)
- GetUserTimelineAsync(Guid userId, int page, int pageSize, Guid? currentUserId)

#### Step 42: Create ISearchService

- SearchTweetsAsync(string query, int page, int pageSize, Guid? currentUserId)
- SearchUsersAsync(string query, int page, int pageSize, Guid? currentUserId)
- GetTrendingHashtagsAsync(int count)
- GetTweetsByHashtagAsync(string hashtag, int page, int pageSize, Guid? currentUserId)

#### Step 43: Create INotificationService

- GetNotificationsAsync(Guid userId, int page, int pageSize)
- GetUnreadCountAsync(Guid userId)
- MarkAsReadAsync(Guid userId, Guid notificationId)
- MarkAllAsReadAsync(Guid userId)
- CreateNotificationAsync(NotificationType type, Guid userId, Guid actorId, Guid? tweetId)

#### Step 44: Create IDirectMessageService

- SendMessageAsync(Guid senderId, SendMessageRequest request)
- GetConversationsAsync(Guid userId, int page, int pageSize)
- GetMessagesAsync(Guid userId, Guid otherUserId, int page, int pageSize)
- MarkAsReadAsync(Guid userId, Guid conversationUserId)

### 6.6 Service Implementations

#### Step 45: Implement All Services

For each service interface, create implementation in `Services/Implementations/`:

- Inject required repositories and services via constructor
- Implement business logic
- Use AutoMapper for DTO mapping
- Handle validation
- Throw appropriate exceptions
- Create notifications where needed

### 6.7 Mapping Profiles

#### Step 46: Create AutoMapper Profiles

- UserProfile: User -> UserDto, UserProfileDto, UserSummaryDto
- TweetProfile: Tweet -> TweetDto, TweetDetailsDto
- NotificationProfile: Notification -> NotificationDto
- MessageProfile: DirectMessage -> MessageDto

### 6.8 Dependency Injection

#### Step 47: Create DependencyInjection.cs

- Register all services
- Register AutoMapper
- Register FluentValidation validators

---

## 7. Infrastructure Layer Implementation

### 7.1 Database Context

#### Step 48: Create ApplicationDbContext

- Inherit from IdentityDbContext
- Define DbSet for each entity
- Override OnModelCreating to apply configurations
- Override SaveChangesAsync for audit fields

### 7.2 Entity Configurations

#### Step 49: Create Entity Configurations using Fluent API

**UserConfiguration**:

- Configure primary key
- Configure unique indexes (Username, Email)
- Configure string lengths
- Configure relationships

**TweetConfiguration**:

- Configure primary key
- Configure self-referencing relationships (ParentTweet)
- Configure string lengths
- Configure indexes for queries

**LikeConfiguration**:

- Configure composite unique index (UserId, TweetId)
- Configure relationships with cascade delete rules

**FollowConfiguration**:

- Configure composite unique index (FollowerId, FollowingId)
- Configure self-referencing relationship on User
- Prevent self-follow at database level

**Other Configurations**:

- Apply similar patterns for all entities

### 7.3 Repository Implementations

#### Step 50: Implement Repository<T>

- Inject ApplicationDbContext
- Implement generic CRUD operations
- Use async/await pattern

#### Step 51: Implement Specific Repositories

- Implement each repository interface
- Add optimized queries using Include, Where, OrderBy
- Implement pagination using Skip/Take

#### Step 52: Implement UnitOfWork

- Implement lazy loading for repositories
- Implement transaction management
- Implement SaveChangesAsync

### 7.4 External Service Implementations

#### Step 53: Implement TokenService

- Generate JWT access tokens
- Generate refresh tokens
- Validate tokens
- Configure token options from appsettings

#### Step 54: Implement CurrentUserService

- Extract user ID from HttpContext
- Extract claims from JWT

#### Step 55: Implement DateTimeService

- Return current DateTime
- Return UTC DateTime

#### Step 56: Implement CacheService

- Use StackExchange.Redis
- Implement cache operations
- Handle connection pooling

#### Step 57: Implement EmailService

- Use SMTP client or SendGrid
- Implement email templates
- Handle failures gracefully

#### Step 58: Implement FileStorageService

- Use Azure Blob Storage / AWS S3 / Local Storage
- Implement file upload with validation
- Generate secure URLs

### 7.5 Identity Configuration

#### Step 59: Configure ASP.NET Identity

- Create ApplicationUser extending IdentityUser
- Configure password requirements
- Configure lockout settings
- Configure two-factor authentication (optional)

### 7.6 Dependency Injection

#### Step 60: Create DependencyInjection.cs

- Register DbContext
- Register repositories
- Register UnitOfWork
- Register external services
- Configure Identity
- Configure JWT authentication

---

## 8. Presentation Layer Implementation

### 8.1 Controllers

#### Step 61: Create BaseApiController

- Add [ApiController] attribute
- Add [Route("api/[controller]")] attribute
- Add common helper methods

#### Step 62: Create AuthController

```
POST /api/auth/register - Register new user
POST /api/auth/login - Login user
POST /api/auth/refresh-token - Refresh access token
POST /api/auth/logout - Logout user
POST /api/auth/change-password - Change password
POST /api/auth/forgot-password - Request password reset
POST /api/auth/reset-password - Reset password with token
```

#### Step 63: Create UsersController

```
GET /api/users/{username} - Get user profile
PUT /api/users/profile - Update current user profile
POST /api/users/profile-image - Upload profile image
POST /api/users/header-image - Upload header image
GET /api/users/{username}/followers - Get user's followers
GET /api/users/{username}/following - Get user's following
GET /api/users/suggestions - Get suggested users
```

#### Step 64: Create TweetsController

```
POST /api/tweets - Create tweet
GET /api/tweets/{id} - Get tweet by ID
PUT /api/tweets/{id} - Update tweet
DELETE /api/tweets/{id} - Delete tweet
GET /api/tweets/{id}/replies - Get tweet replies
GET /api/users/{username}/tweets - Get user's tweets
```

#### Step 65: Create FollowsController

```
POST /api/follows/{username} - Follow user
DELETE /api/follows/{username} - Unfollow user
```

#### Step 66: Create LikesController

```
POST /api/tweets/{id}/likes - Like tweet
DELETE /api/tweets/{id}/likes - Unlike tweet
GET /api/tweets/{id}/likes - Get users who liked
GET /api/users/{username}/likes - Get user's liked tweets
```

#### Step 67: Create RetweetsController

```
POST /api/tweets/{id}/retweets - Retweet
DELETE /api/tweets/{id}/retweets - Undo retweet
GET /api/tweets/{id}/retweets - Get users who retweeted
```

#### Step 68: Create TimelineController

```
GET /api/timeline - Get home timeline
GET /api/timeline/{username} - Get user timeline
```

#### Step 69: Create SearchController

```
GET /api/search/tweets?q={query} - Search tweets
GET /api/search/users?q={query} - Search users
GET /api/search/trending - Get trending hashtags
GET /api/search/hashtag/{tag} - Get tweets by hashtag
```

#### Step 70: Create NotificationsController

```
GET /api/notifications - Get notifications
GET /api/notifications/unread-count - Get unread count
PUT /api/notifications/{id}/read - Mark as read
PUT /api/notifications/read-all - Mark all as read
```

#### Step 71: Create DirectMessagesController

```
GET /api/messages/conversations - Get conversations
GET /api/messages/{username} - Get messages with user
POST /api/messages - Send message
PUT /api/messages/{username}/read - Mark conversation as read
```

### 8.2 Middleware

#### Step 72: Create ExceptionHandlingMiddleware

- Catch all unhandled exceptions
- Log exceptions
- Return appropriate HTTP status codes
- Return standardized error responses

#### Step 73: Create RequestLoggingMiddleware

- Log incoming requests
- Log response status codes
- Measure request duration

### 8.3 Filters

#### Step 74: Create ApiExceptionFilterAttribute

- Handle specific application exceptions
- Map exceptions to HTTP status codes
- Return ProblemDetails response

### 8.4 API Configuration

#### Step 75: Configure Program.cs

- Add services (DI containers)
- Add authentication/authorization
- Add CORS policy
- Add rate limiting
- Add response caching
- Add Swagger
- Configure middleware pipeline

#### Step 76: Configure appsettings.json

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "..."
  },
  "JwtSettings": {
    "Secret": "...",
    "Issuer": "...",
    "Audience": "...",
    "AccessTokenExpirationMinutes": 15,
    "RefreshTokenExpirationDays": 7
  },
  "Redis": {
    "ConnectionString": "..."
  },
  "Email": {
    "SmtpHost": "...",
    "SmtpPort": 587,
    "Username": "...",
    "Password": "..."
  },
  "FileStorage": {
    "Provider": "Azure|AWS|Local",
    "ConnectionString": "..."
  }
}
```

---

## 9. Database Design

### 9.1 Inheritance Hierarchy

#### Base Classes Inheritance Structure

```
BaseEntity (Abstract Base)
    ├── Id (Guid)
    ├── DomainEvents (List<IDomainEvent>)
    └── Methods: AddDomainEvent(), RemoveDomainEvent(), ClearDomainEvents()

AuditableEntity : BaseEntity
    ├── CreatedAt (DateTime)
    ├── CreatedBy (string)
    ├── LastModifiedAt (DateTime?)
    └── LastModifiedBy (string?)

ISoftDelete (Interface)
    ├── IsDeleted (bool)
    ├── DeletedAt (DateTime?)
    └── DeletedBy (string?)
```

#### Entity Inheritance Breakdown

**Entities Inheriting from AuditableEntity:**

- ✅ **User** - Tracks who created/modified user records
- ✅ **Tweet** - Tracks tweet creation and updates
- ✅ **Notification** - Tracks notification creation
- ✅ **DirectMessage** - Tracks message creation

**Entities Inheriting from BaseEntity (Simple tracking):**

- ✅ **Like** - Only needs Id and basic tracking
- ✅ **Retweet** - Only needs Id and basic tracking
- ✅ **Follow** - Only needs Id and basic tracking
- ✅ **Hashtag** - Only needs Id and basic tracking
- ✅ **Media** - Only needs Id and basic tracking

**Entities Implementing ISoftDelete:**

- ✅ **User** - Users can be soft-deleted (deactivated)
- ✅ **Tweet** - Tweets can be soft-deleted (hidden, not removed)

### 9.2 Entity Relationship Diagram (ERD)

```
┌─────────────────────────────────────────────────────┐
│                    BaseEntity                       │
│  (Abstract - All entities inherit from this)        │
├─────────────────────────────────────────────────────┤
│ + Id: Guid (PK)                                     │
│ + DomainEvents: List<IDomainEvent>                  │
└─────────────────────────────────────────────────────┘
                         ▲
                         │ inherits
                         │
┌─────────────────────────────────────────────────────┐
│              AuditableEntity : BaseEntity           │
│  (Adds audit fields for creation/modification)      │
├─────────────────────────────────────────────────────┤
│ + CreatedAt: DateTime                               │
│ + CreatedBy: string                                 │
│ + LastModifiedAt: DateTime?                         │
│ + LastModifiedBy: string?                           │
└─────────────────────────────────────────────────────┘
                         ▲
                         │ inherits
            ┌────────────┼────────────┐
            │            │            │
     ┌──────▼─────┐ ┌───▼────┐ ┌────▼──────┐
     │   User     │ │ Tweet  │ │Notification│
     └────────────┘ └────────┘ └───────────┘


┌─────────────────┐       ┌─────────────────┐
│     Users       │       │     Tweets      │
├─────────────────┤       ├─────────────────┤
│ Id (PK)         │───┐   │ Id (PK)         │
│ Username        │   │   │ Content         │
│ Email           │   │   │ UserId (FK)     │──┐
│ DisplayName     │   │   │ ParentTweetId   │──┼─(self-ref)
│ Bio             │   │   │ QuotedTweetId   │──┘
│ ProfileImageUrl │   │   │ TweetType       │
│ IsDeleted       │   │   │ LikesCount      │
│ CreatedAt       │   │   │ IsDeleted       │
│ CreatedBy       │   │   │ CreatedAt       │
└─────────────────┘   │   └─────────────────┘
        │             │           │
        │             └───────────┤
        │                         │
┌───────┴─────────┐     ┌────────┴────────┐
│     Follows     │     │      Likes      │
├─────────────────┤     ├─────────────────┤
│ Id (PK)         │     │ Id (PK)         │
│ FollowerId (FK) │     │ UserId (FK)     │
│ FollowingId(FK) │     │ TweetId (FK)    │
│ CreatedAt       │     │ CreatedAt       │
└─────────────────┘     └─────────────────┘

┌─────────────────┐     ┌─────────────────┐
│    Retweets     │     │  Notifications  │
├─────────────────┤     ├─────────────────┤
│ Id (PK)         │     │ Id (PK)         │
│ UserId (FK)     │     │ UserId (FK)     │
│ TweetId (FK)    │     │ ActorId (FK)    │
│ CreatedAt       │     │ Type            │
└─────────────────┘     │ TweetId (FK)    │
                        │ IsRead          │
                        │ CreatedAt       │
                        └─────────────────┘

┌─────────────────┐     ┌─────────────────┐
│ DirectMessages  │     │    Hashtags     │
├─────────────────┤     ├─────────────────┤
│ Id (PK)         │     │ Id (PK)         │
│ SenderId (FK)   │     │ Tag             │
│ ReceiverId (FK) │     │ TweetCount      │
│ Content         │     │ CreatedAt       │
│ IsRead          │     └─────────────────┘
│ CreatedAt       │
└─────────────────┘     ┌─────────────────┐
                        │ TweetHashtags   │
┌─────────────────┐     ├─────────────────┤
│     Media       │     │ TweetId (FK)    │
├─────────────────┤     │ HashtagId (FK)  │
│ Id (PK)         │     └─────────────────┘
│ TweetId (FK)    │
│ Url             │
│ Type            │
└─────────────────┘
```

### 9.3 Detailed Relationship Explanations

#### 1. User Entity Relationships

**User ←→ Tweet** (One-to-Many)

- One User can create many Tweets
- Each Tweet belongs to one User
- Relationship: `User.Tweets` ←→ `Tweet.User`
- Foreign Key: `Tweet.UserId` references `User.Id`
- Cascade Delete: When User is deleted, their tweets should be soft-deleted

**User ←→ Follow** (Self-Referencing Many-to-Many)

- A User can follow many Users (Following)
- A User can be followed by many Users (Followers)
- Relationship: `User.Following` and `User.Followers`
- Foreign Keys:
  - `Follow.FollowerId` (the one who follows)
  - `Follow.FollowingId` (the one being followed)
- Both reference `User.Id`
- Cascade Delete: DELETE when user is deleted

**User ←→ Like** (One-to-Many)

- One User can like many Tweets
- Relationship: `User.Likes` ←→ `Like.User`
- Foreign Key: `Like.UserId` references `User.Id`
- Cascade Delete: DELETE when user is deleted

**User ←→ Retweet** (One-to-Many)

- One User can retweet many Tweets
- Relationship: `User.Retweets` ←→ `Retweet.User`
- Foreign Key: `Retweet.UserId` references `User.Id`
- Cascade Delete: DELETE when user is deleted

**User ←→ Notification** (Two relationships)

- As Recipient: `User.Notifications` ←→ `Notification.User`
- As Actor: `User.TriggeredNotifications` ←→ `Notification.Actor`
- Foreign Keys:
  - `Notification.UserId` (recipient)
  - `Notification.ActorId` (who triggered it)
- Cascade Delete: DELETE notifications when user is deleted

**User ←→ DirectMessage** (Two relationships)

- As Sender: `User.SentMessages` ←→ `DirectMessage.Sender`
- As Receiver: `User.ReceivedMessages` ←→ `DirectMessage.Receiver`
- Foreign Keys:
  - `DirectMessage.SenderId`
  - `DirectMessage.ReceiverId`
- Cascade Delete: DELETE messages when user is deleted

#### 2. Tweet Entity Relationships

**Tweet ←→ User** (Many-to-One)

- Already explained above

**Tweet ←→ Tweet** (Self-Referencing)

- **For Replies**: `Tweet.ParentTweet` ←→ `Tweet.Replies`
  - `Tweet.ParentTweetId` references parent `Tweet.Id`
  - One tweet can have many replies
  - A reply references one parent tweet
  
- **For Quote Tweets**: `Tweet.QuotedTweet` ←→ `Tweet.Quotes`
  - `Tweet.QuotedTweetId` references quoted `Tweet.Id`
  - One tweet can be quoted many times
  - A quote tweet references one original tweet
- Cascade Delete: NO CASCADE (preserve replies/quotes even if parent is deleted)

**Tweet ←→ Like** (One-to-Many)

- One Tweet can have many Likes
- Relationship: `Tweet.Likes` ←→ `Like.Tweet`
- Foreign Key: `Like.TweetId` references `Tweet.Id`
- Cascade Delete: DELETE when tweet is deleted

**Tweet ←→ Retweet** (One-to-Many)

- One Tweet can have many Retweets
- Relationship: `Tweet.Retweets` ←→ `Retweet.Tweet`
- Foreign Key: `Retweet.TweetId` references `Tweet.Id`
- Cascade Delete: DELETE when tweet is deleted

**Tweet ←→ Hashtag** (Many-to-Many)

- One Tweet can have many Hashtags
- One Hashtag can be in many Tweets
- Join Table: `TweetHashtags`
- Foreign Keys:
  - `TweetHashtags.TweetId` references `Tweet.Id`
  - `TweetHashtags.HashtagId` references `Hashtag.Id`
- Cascade Delete: DELETE join record when tweet or hashtag is deleted

**Tweet ←→ Media** (One-to-Many)

- One Tweet can have many Media items (up to 4 images or 1 video)
- Relationship: `Tweet.Media` ←→ `Media.Tweet`
- Foreign Key: `Media.TweetId` references `Tweet.Id`
- Cascade Delete: DELETE media when tweet is deleted

**Tweet ←→ Notification** (One-to-Many)

- One Tweet can trigger many Notifications
- Relationship: `Tweet.Notifications` ←→ `Notification.Tweet`
- Foreign Key: `Notification.TweetId` references `Tweet.Id` (nullable)
- Cascade Delete: DELETE notifications when tweet is deleted

#### 3. Junction/Join Tables

**Follow** (User ←→ User)

- Junction table for User following relationship
- Composite unique index on (FollowerId, FollowingId)
- Prevents duplicate follows

**Like** (User ←→ Tweet)

- Junction table with timestamp
- Composite unique index on (UserId, TweetId)
- Prevents duplicate likes

**Retweet** (User ←→ Tweet)

- Junction table with timestamp
- Composite unique index on (UserId, TweetId)
- Prevents duplicate retweets

**TweetHashtags** (Tweet ←→ Hashtag)

- Pure junction table for many-to-many
- Composite unique index on (TweetId, HashtagId)

### 9.4 Cardinality Summary

| Relationship | Type | Cardinality | Navigation |
|--------------|------|-------------|------------|
| User → Tweet | One-to-Many | 1:N | User.Tweets |
| Tweet → User | Many-to-One | N:1 | Tweet.User |
| User → User (Follow) | Many-to-Many | N:M | User.Following, User.Followers |
| Tweet → Tweet (Reply) | Self-Reference | 1:N | Tweet.Replies, Tweet.ParentTweet |
| Tweet → Tweet (Quote) | Self-Reference | 1:N | Tweet.Quotes, Tweet.QuotedTweet |
| User → Like | One-to-Many | 1:N | User.Likes |
| Tweet → Like | One-to-Many | 1:N | Tweet.Likes |
| User → Retweet | One-to-Many | 1:N | User.Retweets |
| Tweet → Retweet | One-to-Many | 1:N | Tweet.Retweets |
| Tweet → Hashtag | Many-to-Many | N:M | Tweet.Hashtags, Hashtag.Tweets |
| Tweet → Media | One-to-Many | 1:N | Tweet.Media |
| User → Notification (Recipient) | One-to-Many | 1:N | User.Notifications |
| User → Notification (Actor) | One-to-Many | 1:N | User.TriggeredNotifications |
| Tweet → Notification | One-to-Many | 1:N | Tweet.Notifications |
| User → DirectMessage (Sender) | One-to-Many | 1:N | User.SentMessages |
| User → DirectMessage (Receiver) | One-to-Many | 1:N | User.ReceivedMessages |

### 9.5 Cascade Delete Rules

#### DELETE CASCADE (Delete related records)

- User deleted → Delete Follow records (both as follower and following)
- User deleted → Delete Like records
- User deleted → Delete Retweet records
- User deleted → Delete Notifications (as recipient and actor)
- User deleted → Delete DirectMessages (sent and received)
- Tweet deleted → Delete Like records
- Tweet deleted → Delete Retweet records
- Tweet deleted → Delete Media files
- Tweet deleted → Delete TweetHashtag join records
- Tweet deleted → Delete Notifications related to it

#### NO CASCADE (Keep records, set FK to null or restrict)

- User deleted → Tweets are SOFT-DELETED (IsDeleted = true)
- Tweet deleted (parent) → Replies remain (ParentTweetId = null or keep as reference)
- Tweet deleted (original) → Quote tweets remain (QuotedTweetId = null or keep as reference)

### 9.6 Database Constraints

#### Unique Constraints

```sql
-- Prevent duplicate usernames
ALTER TABLE Users ADD CONSTRAINT UQ_Users_Username UNIQUE (Username);

-- Prevent duplicate emails
ALTER TABLE Users ADD CONSTRAINT UQ_Users_Email UNIQUE (Email);

-- Prevent duplicate follows
ALTER TABLE Follows ADD CONSTRAINT UQ_Follows_Follower_Following 
    UNIQUE (FollowerId, FollowingId);

-- Prevent duplicate likes
ALTER TABLE Likes ADD CONSTRAINT UQ_Likes_User_Tweet 
    UNIQUE (UserId, TweetId);

-- Prevent duplicate retweets
ALTER TABLE Retweets ADD CONSTRAINT UQ_Retweets_User_Tweet 
    UNIQUE (UserId, TweetId);

-- Prevent duplicate hashtags
ALTER TABLE Hashtags ADD CONSTRAINT UQ_Hashtags_Tag UNIQUE (Tag);

-- Prevent duplicate tweet-hashtag associations
ALTER TABLE TweetHashtags ADD CONSTRAINT UQ_TweetHashtags_Tweet_Hashtag 
    UNIQUE (TweetId, HashtagId);
```

#### Check Constraints

```sql
-- Ensure tweet content length
ALTER TABLE Tweets ADD CONSTRAINT CK_Tweets_Content_Length 
    CHECK (LEN(Content) <= 280);

-- Ensure username length
ALTER TABLE Users ADD CONSTRAINT CK_Users_Username_Length 
    CHECK (LEN(Username) BETWEEN 4 AND 15);

-- Ensure user cannot follow themselves
ALTER TABLE Follows ADD CONSTRAINT CK_Follows_No_Self_Follow 
    CHECK (FollowerId <> FollowingId);

-- Ensure counters are non-negative
ALTER TABLE Users ADD CONSTRAINT CK_Users_FollowersCount_NonNegative 
    CHECK (FollowersCount >= 0);
ALTER TABLE Users ADD CONSTRAINT CK_Users_FollowingCount_NonNegative 
    CHECK (FollowingCount >= 0);
ALTER TABLE Tweets ADD CONSTRAINT CK_Tweets_LikesCount_NonNegative 
    CHECK (LikesCount >= 0);
```

### 9.2 Database Migrations

#### Step 77: Create Initial Migration

```
> dotnet ef migrations add InitialCreate -p src/TwitterClone.Infrastructure -s src/TwitterClone.API
```

#### Step 78: Update Database

```
> dotnet ef database update -p src/TwitterClone.Infrastructure -s src/TwitterClone.API
```

### 9.3 Indexes to Create

#### Step 79: Create Performance Indexes

- Users: Username, Email
- Tweets: UserId, CreatedAt, ParentTweetId
- Likes: (UserId, TweetId) unique
- Follows: (FollowerId, FollowingId) unique
- Retweets: (UserId, TweetId) unique
- Notifications: UserId, IsRead, CreatedAt
- DirectMessages: SenderId, ReceiverId, CreatedAt
- Hashtags: Tag

---

## 10. Authentication & Authorization

### 10.1 JWT Configuration

#### Step 80: Configure JWT Authentication

- Set up JWT bearer authentication
- Configure token validation parameters
- Set token expiration times
- Implement refresh token rotation

### 10.2 Authorization Policies

#### Step 81: Create Authorization Policies

- **RequireAuthenticatedUser**: Basic authentication required
- **RequireVerifiedEmail**: Email verification required
- **RequireOwnership**: Resource ownership verification

### 10.3 Security Considerations

#### Step 82: Implement Security Best Practices

- Hash passwords using BCrypt/Argon2
- Use HTTPS everywhere
- Implement rate limiting
- Add request validation
- Sanitize user inputs
- Implement CORS properly
- Use secure cookie settings
- Add security headers

---

## 11. API Endpoints

### 11.1 Complete API Reference

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | /api/auth/register | Register new user | No |
| POST | /api/auth/login | User login | No |
| POST | /api/auth/refresh-token | Refresh token | No |
| POST | /api/auth/logout | User logout | Yes |
| POST | /api/auth/change-password | Change password | Yes |
| GET | /api/users/{username} | Get user profile | Optional |
| PUT | /api/users/profile | Update profile | Yes |
| POST | /api/users/profile-image | Upload profile image | Yes |
| GET | /api/users/{username}/followers | Get followers | Optional |
| GET | /api/users/{username}/following | Get following | Optional |
| POST | /api/tweets | Create tweet | Yes |
| GET | /api/tweets/{id} | Get tweet | Optional |
| PUT | /api/tweets/{id} | Update tweet | Yes |
| DELETE | /api/tweets/{id} | Delete tweet | Yes |
| GET | /api/tweets/{id}/replies | Get replies | Optional |
| POST | /api/follows/{username} | Follow user | Yes |
| DELETE | /api/follows/{username} | Unfollow user | Yes |
| POST | /api/tweets/{id}/likes | Like tweet | Yes |
| DELETE | /api/tweets/{id}/likes | Unlike tweet | Yes |
| POST | /api/tweets/{id}/retweets | Retweet | Yes |
| DELETE | /api/tweets/{id}/retweets | Undo retweet | Yes |
| GET | /api/timeline | Get home timeline | Yes |
| GET | /api/search/tweets | Search tweets | Optional |
| GET | /api/search/users | Search users | Optional |
| GET | /api/search/trending | Get trending | No |
| GET | /api/notifications | Get notifications | Yes |
| PUT | /api/notifications/read-all | Mark all read | Yes |
| GET | /api/messages/conversations | Get conversations | Yes |
| POST | /api/messages | Send message | Yes |

### 11.2 Response Format

#### Step 83: Define Standard Response Format

```json
// Success Response
{
  "success": true,
  "data": { ... },
  "message": null
}

// Error Response
{
  "success": false,
  "data": null,
  "message": "Error message",
  "errors": [
    {
      "field": "fieldName",
      "message": "Validation error"
    }
  ]
}

// Paginated Response
{
  "success": true,
  "data": {
    "items": [ ... ],
    "pageNumber": 1,
    "pageSize": 20,
    "totalPages": 5,
    "totalCount": 100,
    "hasPreviousPage": false,
    "hasNextPage": true
  }
}
```

---

## 12. Error Handling

### 12.1 Exception Types

#### Step 84: Create Custom Exceptions

- **NotFoundException**: Resource not found (404)
- **UnauthorizedException**: Authentication failed (401)
- **ForbiddenException**: Authorization failed (403)
- **ValidationException**: Validation errors (400)
- **ConflictException**: Resource conflict (409)
- **BadRequestException**: Bad request (400)

### 12.2 Global Exception Handler

#### Step 85: Implement Global Exception Handler

- Map exceptions to HTTP status codes
- Log exceptions appropriately
- Return consistent error format
- Hide sensitive information in production

---

## 13. Validation

### 13.1 Input Validation

#### Step 86: Implement Validation Strategy

- Use FluentValidation for DTO validation
- Use Data Annotations for simple validation
- Implement domain validation in entities
- Return detailed validation errors

### 13.2 Validation Rules

#### Step 87: Define Validation Rules

**User Registration**:

- Username: 4-15 characters, alphanumeric and underscore only
- Email: Valid email format, unique
- Password: 8+ characters, uppercase, lowercase, digit, special char
- DisplayName: 1-50 characters

**Tweet Creation**:

- Content: 1-280 characters
- Media: Max 4 images or 1 video/gif

**Profile Update**:

- Bio: Max 160 characters
- Location: Max 30 characters
- Website: Valid URL format

---

## 14. Logging & Monitoring

### 14.1 Logging Configuration

#### Step 88: Configure Serilog

- Log to console in development
- Log to file with rolling policy
- Log to centralized logging (Seq, ELK, etc.)
- Configure log levels per namespace

### 14.2 What to Log

#### Step 89: Implement Logging Strategy

- Request/Response logging (exclude sensitive data)
- Authentication events
- Business operations (tweet created, user followed)
- Errors and exceptions
- Performance metrics

### 14.3 Health Checks

#### Step 90: Implement Health Checks

- Database connectivity
- Redis connectivity
- External services (email, storage)
- Create health check endpoint

---

## 15. Testing Strategy

### 15.1 Unit Tests

#### Step 91: Domain Layer Tests

- Test entity creation and validation
- Test value objects
- Test domain events
- Test business logic methods

#### Step 92: Application Layer Tests

- Test service methods
- Mock repositories
- Test validation rules
- Test mapping profiles

### 15.2 Integration Tests

#### Step 93: Infrastructure Layer Tests

- Test repository implementations
- Use in-memory database
- Test database queries

#### Step 94: API Integration Tests

- Test complete API endpoints
- Use WebApplicationFactory
- Test authentication flows
- Test authorization

### 15.3 Test Coverage Goals

#### Step 95: Coverage Targets

- Domain Layer: 90%+
- Application Layer: 80%+
- Infrastructure Layer: 70%+
- API Layer: 70%+

---

## 16. Deployment

### 16.1 Docker Configuration

#### Step 96: Create Dockerfile

```dockerfile
# Build stage
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY . .
RUN dotnet restore
RUN dotnet publish -c Release -o /app

# Runtime stage
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build /app .
EXPOSE 80
ENTRYPOINT ["dotnet", "TwitterClone.API.dll"]
```

#### Step 97: Create docker-compose.yml

- API service
- SQL Server service
- Redis service
- Configure networking
- Configure volumes

### 16.2 CI/CD Pipeline

#### Step 98: Configure GitHub Actions

- Build on PR
- Run tests
- Code coverage report
- Deploy to staging on merge
- Deploy to production on release

### 16.3 Production Considerations

#### Step 99: Production Checklist

- [ ] Environment variables for secrets
- [ ] Database connection pooling
- [ ] Redis connection pooling
- [ ] HTTPS configuration
- [ ] CORS configuration
- [ ] Rate limiting
- [ ] Logging configuration
- [ ] Health check endpoints
- [ ] Swagger disabled in production
- [ ] Exception details hidden

### 16.4 Scaling Considerations

#### Step 100: Scaling Strategy

- Horizontal scaling with load balancer
- Database read replicas
- Redis cluster for caching
- CDN for static content
- Message queue for async operations (future)

---

## Quick Start Commands

```powershell
# 1. Create solution structure
dotnet new sln -n TwitterClone
dotnet new classlib -n TwitterClone.Domain -o src/TwitterClone.Domain
dotnet new classlib -n TwitterClone.Application -o src/TwitterClone.Application
dotnet new classlib -n TwitterClone.Infrastructure -o src/TwitterClone.Infrastructure
dotnet new webapi -n TwitterClone.API -o src/TwitterClone.API

# 2. Add to solution
dotnet sln add src/TwitterClone.Domain/TwitterClone.Domain.csproj
dotnet sln add src/TwitterClone.Application/TwitterClone.Application.csproj
dotnet sln add src/TwitterClone.Infrastructure/TwitterClone.Infrastructure.csproj
dotnet sln add src/TwitterClone.API/TwitterClone.API.csproj

# 3. Add references
dotnet add src/TwitterClone.Application reference src/TwitterClone.Domain
dotnet add src/TwitterClone.Infrastructure reference src/TwitterClone.Application
dotnet add src/TwitterClone.API reference src/TwitterClone.Infrastructure
dotnet add src/TwitterClone.API reference src/TwitterClone.Application

# 4. Install packages (Application Layer)
dotnet add src/TwitterClone.Application package AutoMapper.Extensions.Microsoft.DependencyInjection
dotnet add src/TwitterClone.Application package FluentValidation.DependencyInjectionExtensions

# 5. Install packages (Infrastructure Layer)
dotnet add src/TwitterClone.Infrastructure package Microsoft.EntityFrameworkCore.SqlServer
dotnet add src/TwitterClone.Infrastructure package Microsoft.EntityFrameworkCore.Tools
dotnet add src/TwitterClone.Infrastructure package Microsoft.AspNetCore.Identity.EntityFrameworkCore
dotnet add src/TwitterClone.Infrastructure package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add src/TwitterClone.Infrastructure package StackExchange.Redis

# 6. Install packages (API Layer)
dotnet add src/TwitterClone.API package Swashbuckle.AspNetCore
dotnet add src/TwitterClone.API package Serilog.AspNetCore
dotnet add src/TwitterClone.API package Serilog.Sinks.Console

# 7. Create migration
dotnet ef migrations add InitialCreate -p src/TwitterClone.Infrastructure -s src/TwitterClone.API

# 8. Update database
dotnet ef database update -p src/TwitterClone.Infrastructure -s src/TwitterClone.API

# 9. Run application
dotnet run --project src/TwitterClone.API
```

---

## Additional Resources

- [Clean Architecture by Robert C. Martin](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Microsoft .NET Architecture Guides](https://docs.microsoft.com/en-us/dotnet/architecture/)
- [Entity Framework Core Documentation](https://docs.microsoft.com/en-us/ef/core/)
- [ASP.NET Core Documentation](https://docs.microsoft.com/en-us/aspnet/core/)
- [FluentValidation Documentation](https://docs.fluentvalidation.net/)
- [AutoMapper Documentation](https://docs.automapper.org/)

---

**Created**: December 25, 2025  
**Version**: 1.0  
**Author**: Development Team
