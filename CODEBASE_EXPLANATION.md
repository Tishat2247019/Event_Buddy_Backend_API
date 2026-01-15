# Event Buddy Backend API - Codebase Explanation

## Table of Contents
1. [Overview](#overview)
2. [Architecture & Tech Stack](#architecture--tech-stack)
3. [Project Structure](#project-structure)
4. [Database Schema](#database-schema)
5. [Core Modules](#core-modules)
6. [Authentication & Authorization](#authentication--authorization)
7. [API Endpoints](#api-endpoints)
8. [Business Logic & Validation](#business-logic--validation)
9. [Key Features](#key-features)
10. [Development Workflow](#development-workflow)

---

## Overview

**Event Buddy** is a RESTful backend service for managing and booking event seats. It provides a comprehensive event management system with three levels of access:
- **Public APIs**: Browse and search events without authentication
- **User APIs**: Authenticated users can book seats and manage their bookings
- **Admin APIs**: Administrative users can create, update, and delete events

### Key Capabilities
- Event browsing (upcoming, past, all events)
- Event search functionality
- User registration and JWT-based authentication
- Seat booking with capacity enforcement
- Admin dashboard capabilities
- File upload for event photos
- Role-based access control (RBAC)

---

## Architecture & Tech Stack

### Backend Framework
- **NestJS**: A progressive Node.js framework for building efficient, reliable server-side applications
- **TypeScript**: Strongly-typed programming language that builds on JavaScript

### Database & ORM
- **PostgreSQL**: Robust relational database for data persistence
- **TypeORM**: Object-Relational Mapping library for TypeScript/JavaScript

### Authentication
- **JWT (JSON Web Tokens)**: Secure, stateless authentication
- **Passport**: Authentication middleware with JWT strategy
- **Bcrypt**: Password hashing for security

### API Documentation
- **Swagger/OpenAPI**: Interactive API documentation at `/api` endpoint

### File Handling
- **Multer**: Middleware for handling multipart/form-data (file uploads)

### Validation
- **class-validator**: Decorator-based validation for DTOs
- **class-transformer**: Transformation of plain objects to class instances

### Development Dependencies
- **Jest**: Testing framework
- **ESLint**: Code linting
- **Prettier**: Code formatting
- **TypeScript ESLint**: TypeScript-specific linting rules

---

## Project Structure

```
Event_Buddy_Backend_API/
├── src/
│   ├── auth/                    # Authentication module
│   │   ├── decorators/          # Custom decorators (e.g., @Roles)
│   │   ├── dto/                 # Data Transfer Objects (RegisterDto, LoginDto)
│   │   ├── entities/            # Database entities (User, BlacklistToken)
│   │   ├── guards/              # Route guards (JwtAuthGuard, RolesGuard)
│   │   ├── strategies/          # Passport strategies (JwtStrategy)
│   │   ├── auth.controller.ts   # Auth routes (register, login, logout)
│   │   ├── auth.service.ts      # Auth business logic
│   │   └── auth.module.ts       # Auth module configuration
│   │
│   ├── users/                   # User management module
│   │   ├── entities/            # User entity definition
│   │   ├── users.service.ts     # User CRUD operations
│   │   └── users.module.ts      # User module configuration
│   │
│   ├── events/                  # Event management module
│   │   ├── dto/                 # Event DTOs (CreateEventDto, UpdateEventDto)
│   │   ├── entities/            # Event and EventPhoto entities
│   │   ├── events.controller.ts # Event routes (CRUD, search, stats)
│   │   ├── events.service.ts    # Event business logic
│   │   └── events.module.ts     # Event module configuration
│   │
│   ├── bookings/                # Booking management module
│   │   ├── dto/                 # Booking DTOs
│   │   ├── entities/            # Booking entity
│   │   ├── bookings.controller.ts # Booking routes
│   │   ├── bookings.service.ts  # Booking business logic
│   │   └── bookings.module.ts   # Booking module configuration
│   │
│   ├── config/                  # Configuration files
│   │   └── database.config.ts   # TypeORM database configuration
│   │
│   ├── app.module.ts            # Root application module
│   ├── app.controller.ts        # Root controller
│   ├── app.service.ts           # Root service
│   └── main.ts                  # Application entry point
│
├── uploads/                     # Static files (event photos)
│   └── events/                  # Event photo uploads
│
├── postman/                     # Postman collection for API testing
│
├── test/                        # E2E and unit tests
│
├── .env.example                 # Environment variables template
├── package.json                 # Dependencies and scripts
├── tsconfig.json                # TypeScript configuration
├── nest-cli.json                # NestJS CLI configuration
└── README.md                    # Project documentation
```

---

## Database Schema

### Entities and Relationships

The application uses **4 main entities** with defined relationships:

#### 1. **User Entity** (`users` table)
```typescript
- id: number (Primary Key)
- name: string
- email: string (Unique)
- password: string (Hashed)
- role: enum ('user' | 'admin')
- lastlogin: timestamp (nullable)
- lastLogout: timestamp (nullable)
- createdAt: timestamp
- updatedAt: timestamp
- bookings: Booking[] (One-to-Many)
```

**Purpose**: Stores user information and authentication data.

#### 2. **EventEntity** (`events` table)
```typescript
- id: number (Primary Key)
- name: string
- description: text
- date: timestamp
- capacity: number
- location: Location (embedded object)
  - city: string
  - street: string
  - postalCode: string
- tags: string (comma-separated)
- timeSlot: string
- createdBy: number (Foreign Key → User)
- updatedBy: number (Foreign Key → User)
- createdAt: timestamp
- updatedAt: timestamp
- bookings: Booking[] (One-to-Many)
- photos: EventPhoto[] (One-to-Many, cascade)
- userC: User (Many-to-One, creator)
- userU: User (Many-to-One, updater)
```

**Purpose**: Stores event information and metadata.

#### 3. **Booking Entity** (`bookings` table)
```typescript
- id: number (Primary Key)
- userId: number (Foreign Key → User)
- eventId: number (Foreign Key → Event)
- seats: number
- createdAt: timestamp
- updatedAt: timestamp
- user: User (Many-to-One)
- event: EventEntity (Many-to-One)
```

**Purpose**: Tracks seat bookings made by users for events.

#### 4. **EventPhoto Entity** (`event_photos` table)
```typescript
- id: number (Primary Key)
- url: string (file path)
- eventId: number (Foreign Key → Event)
- event: EventEntity (Many-to-One, onDelete: CASCADE)
```

**Purpose**: Stores event photos with multiple images per event support.

#### 5. **BlacklistToken Entity** (`blacklist_tokens` table)
```typescript
- id: number (Primary Key)
- token: string
- expiresAt: timestamp
```

**Purpose**: Invalidated JWT tokens for logout functionality.

### Entity Relationships Diagram

```
┌──────────┐              ┌──────────────┐              ┌──────────┐
│   User   │──────────────│   Booking    │──────────────│  Event   │
│          │  1        n  │              │  n        1  │          │
└──────────┘              └──────────────┘              └──────────┘
     │                                                        │
     │ 1                                                      │ 1
     │                                                        │
     │ n                                                      │ n
     │                                                        │
     │ (createdBy/updatedBy)                        ┌────────────────┐
     └──────────────────────────────────────────────│  EventPhoto    │
                                                     └────────────────┘
```

---

## Core Modules

### 1. Authentication Module (`auth/`)

**Responsibilities**:
- User registration with password hashing
- User login with JWT token generation
- User logout with token blacklisting
- JWT token validation
- Role-based access control

**Key Components**:

#### `auth.service.ts`
- `register()`: Creates new user with hashed password
- `login()`: Validates credentials and returns JWT
- `logout()`: Blacklists token and updates user logout time

#### `auth.controller.ts`
- `POST /auth/register`: Public registration endpoint
- `POST /auth/login`: Public login endpoint
- `POST /auth/logout`: Protected logout endpoint (requires JWT)

#### `jwt.strategy.ts`
- Passport strategy for JWT validation
- Extracts user ID and role from JWT payload

#### Guards
- **JwtAuthGuard**: Validates JWT tokens and checks blacklist
- **RolesGuard**: Enforces role-based access control

#### Decorators
- **@Roles(...)**: Custom decorator to specify required roles for endpoints

### 2. Users Module (`users/`)

**Responsibilities**:
- User CRUD operations
- Email lookup for authentication
- Login/logout timestamp tracking

**Key Components**:

#### `users.service.ts`
- `create()`: Creates new user record
- `findByEmail()`: Retrieves user by email
- `upLastLogin()`: Updates last login timestamp
- `upLastLogout()`: Updates last logout timestamp

### 3. Events Module (`events/`)

**Responsibilities**:
- Event CRUD operations (Admin only)
- Public event browsing
- Event search functionality
- Event statistics
- Photo uploads

**Key Components**:

#### `events.service.ts`
- `create()`: Creates new event (Admin)
- `update()`: Updates event details (Admin)
- `delete()`: Deletes event (Admin)
- `findById()`: Retrieves single event
- `getUpcoming()`: Returns future events
- `getPrevious()`: Returns past events
- `getAllEventsAdmin()`: Returns all events with relations (Admin)
- `getAllEventsPublic()`: Returns all events for public view
- `searchEvents()`: Searches events by name/description
- `getEventStats()`: Returns booking statistics for an event
- `addPhoto()`: Associates photo with event

#### `events.controller.ts`

**Public Routes**:
- `GET /events/upcoming`: Browse upcoming events
- `GET /events/previous`: Browse past events
- `GET /public/events`: View all events
- `GET /events/:id`: View single event details
- `GET /events/:id/stats`: View event statistics
- `GET /events/search?q=query`: Search events

**Admin Routes** (requires JWT + 'admin' role):
- `GET /admin/events`: List all events with full details
- `POST /admin/events`: Create new event
- `PATCH /admin/events/:id`: Update event
- `DELETE /admin/events/:id`: Delete event
- `POST /admin/:eventId/photos`: Upload event photo

### 4. Bookings Module (`bookings/`)

**Responsibilities**:
- Seat booking with validation
- Booking retrieval for users
- Booking cancellation

**Key Components**:

#### `bookings.service.ts`
- `bookSeats()`: Creates or updates booking with validations:
  - Checks seat count (1-4 seats per booking)
  - Validates event exists
  - Prevents booking past events
  - Enforces capacity limits
  - Enforces 4-seat max per user per event
  - Updates existing booking if user already booked
- `getMyBookings()`: Retrieves all user's bookings
- `cancelBooking()`: Cancels booking (only owner can cancel)

#### `bookings.controller.ts`

**Protected Routes** (requires JWT):
- `POST /bookings/:eventId`: Book seats for event
- `GET /bookings/mine`: Get user's bookings
- `DELETE /bookings/:bookingId`: Cancel booking

---

## Authentication & Authorization

### Authentication Flow

1. **Registration** (`POST /auth/register`):
   ```
   User submits: { name, email, password }
   → Password hashed with bcrypt (10 rounds)
   → User created with default role 'user'
   → Returns user info (without password)
   ```

2. **Login** (`POST /auth/login`):
   ```
   User submits: { email, password }
   → System validates credentials
   → Password compared using bcrypt
   → JWT signed with payload: { sub: userId, role: userRole }
   → Last login timestamp updated
   → Returns: { access_token, user }
   ```

3. **Protected Request**:
   ```
   Client sends: Authorization: Bearer <token>
   → JwtAuthGuard extracts token
   → Checks if token is blacklisted
   → Validates token signature
   → JwtStrategy validates and extracts payload
   → Request object populated with user: { userId, role }
   → RolesGuard checks if user role matches required roles
   ```

4. **Logout** (`POST /auth/logout`):
   ```
   User sends JWT in Authorization header
   → Token decoded to get expiry
   → Token added to blacklist table
   → Last logout timestamp updated
   → Token becomes invalid for future requests
   ```

### Authorization Levels

#### Public Access (No authentication)
- View events (upcoming, past, all, single)
- Search events
- View event statistics

#### User Access (JWT required, 'user' or 'admin' role)
- Book seats for events
- View own bookings
- Cancel own bookings

#### Admin Access (JWT required, 'admin' role only)
- All user permissions
- Create events
- Update events
- Delete events
- View all events with full details
- Upload event photos

### Security Features

1. **Password Security**:
   - Bcrypt hashing with salt rounds (10)
   - Passwords never returned in API responses

2. **JWT Security**:
   - Tokens signed with secret key from environment
   - Configurable expiration time
   - Token blacklisting for logout

3. **Input Validation**:
   - DTOs with class-validator decorators
   - Global validation pipe with whitelist
   - Prevents unwanted properties

4. **Authorization Checks**:
   - Role-based guards on sensitive endpoints
   - User ownership verification (e.g., can only cancel own bookings)

---

## API Endpoints

### Authentication Endpoints
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `/auth/register` | Public | Register new user |
| POST | `/auth/login` | Public | Login and get JWT |
| POST | `/auth/logout` | Protected | Logout and invalidate token |

### Public Event Endpoints
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/events/upcoming` | Public | Get future events |
| GET | `/events/previous` | Public | Get past events |
| GET | `/public/events` | Public | Get all events |
| GET | `/events/:id` | Public | Get single event |
| GET | `/events/:id/stats` | Public | Get event statistics |
| GET | `/events/search?q=query` | Public | Search events |

### Admin Event Endpoints
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/admin/events` | Admin | Get all events (full details) |
| POST | `/admin/events` | Admin | Create new event |
| PATCH | `/admin/events/:id` | Admin | Update event |
| DELETE | `/admin/events/:id` | Admin | Delete event |
| POST | `/admin/:eventId/photos` | Admin | Upload event photo |

### Booking Endpoints
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `/bookings/:eventId` | User/Admin | Book seats |
| GET | `/bookings/mine` | User/Admin | Get user's bookings |
| DELETE | `/bookings/:bookingId` | User/Admin | Cancel booking |

---

## Business Logic & Validation

### Event Management Rules

1. **Event Creation** (Admin only):
   - All required fields validated via DTOs
   - Date stored as timestamp
   - Location object with city, street, postalCode
   - CreatedBy field set to admin's user ID

2. **Event Updates** (Admin only):
   - Partial updates supported
   - Location merged with existing if provided
   - UpdatedBy field set to admin's user ID
   - Returns updated event with success message

3. **Event Deletion** (Admin only):
   - Cascade deletes associated photos
   - Orphans booking records (bookings remain for history)

### Booking Rules

#### Validation Rules (enforced in `bookSeats()`):

1. **Seat Count Validation**:
   ```typescript
   if (seats < 1 || seats > 4) {
     throw BadRequestException
   }
   ```
   - Minimum: 1 seat
   - Maximum: 4 seats per booking request

2. **Event Existence**:
   ```typescript
   if (!event) {
     throw NotFoundException
   }
   ```

3. **Past Event Prevention**:
   ```typescript
   if (event.date <= now) {
     throw BadRequestException
   }
   ```
   - Cannot book seats for events that have already occurred

4. **Capacity Enforcement**:
   ```typescript
   const totalBooked = event.bookings.reduce((sum, b) => sum + b.seats, 0);
   if (totalBooked + seats > event.capacity) {
     throw BadRequestException
   }
   ```
   - Prevents overbooking beyond event capacity

5. **Per-User Limit**:
   ```typescript
   const userSeatsBooked = event.bookings
     .filter(b => b.userId === userId)
     .reduce((sum, b) => sum + b.seats, 0);
   
   if (userSeatsBooked + seats > 4) {
     throw BadRequestException
   }
   ```
   - Maximum 4 total seats per user per event
   - Accumulates across multiple bookings

6. **Booking Update Logic**:
   - If user already has booking for event → Update existing (add seats)
   - If user has no booking for event → Create new booking

### Booking Cancellation Rules

1. **Ownership Verification**:
   - User can only cancel their own bookings
   - Admin can cancel any booking

2. **Booking Existence**:
   - Validates booking exists before cancellation

---

## Key Features

### 1. Role-Based Access Control (RBAC)

Implemented using:
- Custom `@Roles()` decorator
- `RolesGuard` for role enforcement
- Two roles: `user` and `admin`

Example usage:
```typescript
@UseGuards(JwtAuthGuard, RolesGuard)
@Roles('admin')
@Post('admin/events')
createEvent() { ... }
```

### 2. JWT Token Blacklisting

- Prevents reuse of tokens after logout
- Stores invalidated tokens with expiry
- Checked on every protected request
- Automatic cleanup possible via cron job (not implemented)

### 3. Event Search

- Case-insensitive search
- Searches in event name and description
- Uses SQL `ILIKE` for pattern matching
- Returns public event information

### 4. Event Statistics

Returns for each event:
- Total capacity
- Total booked seats
- Available seats
- Booking percentage

### 5. File Upload System

- Multer middleware for handling multipart/form-data
- Files stored in `uploads/events/` directory
- Unique filename generation (timestamp + random)
- Multiple photos per event support
- File paths stored in database

### 6. Soft Relations

- Events store `createdBy` and `updatedBy` user IDs
- Tracks which admin created/updated each event
- Relations loaded on demand

### 7. API Documentation

- Swagger UI at `/api` endpoint
- Auto-generated from decorators
- Bearer token authentication support
- Example values and descriptions
- Response schemas

---

## Development Workflow

### Environment Setup

1. **Install Dependencies**:
   ```bash
   npm install
   ```

2. **Configure Environment**:
   - Copy `.env.example` to `.env`
   - Set database credentials
   - Set JWT secret and expiration

3. **Database Setup**:
   - Ensure PostgreSQL is running
   - Create database
   - TypeORM synchronize is enabled (auto-creates tables)

### Running the Application

```bash
# Development mode with hot reload
npm run start:dev

# Production mode
npm run build
npm run start:prod

# Debug mode
npm run start:debug
```

### Code Quality

```bash
# Linting
npm run lint

# Formatting
npm run format

# Testing
npm run test           # Unit tests
npm run test:e2e       # E2E tests
npm run test:cov       # Coverage report
```

### Database Synchronization

**Current Configuration**:
- `synchronize: true` in `database.config.ts`
- Auto-creates/updates tables based on entities
- **⚠️ Not recommended for production**

**Production Best Practice**:
- Use migrations instead of synchronize
- TypeORM migration commands:
  ```bash
  npm run typeorm migration:generate -- -n MigrationName
  npm run typeorm migration:run
  ```

### API Testing

**Swagger UI**: `http://localhost:3000/api`
- Interactive API documentation
- Test endpoints directly
- Bearer token authentication

**Postman Collection**: Available in `postman/` directory
- Pre-configured requests
- Environment variables
- Import to Postman for testing

### Adding New Features

#### Adding a New Module

1. Generate module structure:
   ```bash
   nest g module module-name
   nest g controller module-name
   nest g service module-name
   ```

2. Create entities in `entities/` directory

3. Create DTOs in `dto/` directory

4. Import in `app.module.ts`

#### Adding a New Entity

1. Create entity file with TypeORM decorators
2. Add to entities array in `database.config.ts`
3. Relations will auto-sync (or create migration)

#### Adding Protected Route

```typescript
@UseGuards(JwtAuthGuard, RolesGuard)
@Roles('user', 'admin')
@Get('protected')
protectedRoute(@Request() req) {
  const userId = req.user.userId;
  const userRole = req.user.role;
  // ...
}
```

---

## Configuration Files

### `package.json`
- Dependencies and dev dependencies
- NPM scripts for development
- Jest configuration

### `tsconfig.json`
- TypeScript compiler options
- Module resolution settings
- Path aliases

### `nest-cli.json`
- NestJS CLI configuration
- Build options
- Assets and watching

### `eslint.config.mjs`
- ESLint rules
- TypeScript-specific linting
- Prettier integration

### `.prettierrc`
- Code formatting rules
- Consistent style enforcement

---

## Best Practices Implemented

1. **Separation of Concerns**:
   - Controllers handle HTTP requests
   - Services contain business logic
   - Entities define data structure
   - DTOs validate input

2. **Dependency Injection**:
   - NestJS built-in DI container
   - Loose coupling between components
   - Easy testing with mocks

3. **Validation**:
   - DTO-based validation
   - Class-validator decorators
   - Automatic error responses

4. **Error Handling**:
   - NestJS exception filters
   - Consistent error responses
   - Appropriate HTTP status codes

5. **Security**:
   - Password hashing
   - JWT authentication
   - Role-based authorization
   - Input sanitization (whitelist)

6. **Documentation**:
   - Swagger/OpenAPI annotations
   - Auto-generated API docs
   - README with setup instructions

---

## Future Enhancements (From README)

1. **Email Confirmations**: Send booking confirmation emails
2. **Pagination**: Implement pagination for event lists
3. **Event Image Uploads**: Enhanced photo management (partially implemented)
4. **Admin Dashboard Analytics**: Booking trends and statistics
5. **Advanced Filtering**: Filter events by date range, location, tags
6. **Payment Integration**: Process payments for bookings
7. **Event Categories**: Organize events by categories
8. **Notifications**: Real-time notifications for booking updates
9. **Reviews/Ratings**: Allow users to rate and review events
10. **Token Refresh**: Implement refresh token mechanism

---

## Summary

The Event Buddy Backend API is a well-structured NestJS application that implements a complete event booking system with:

- ✅ **Clean Architecture**: Modular design with clear separation of concerns
- ✅ **Security**: JWT authentication with role-based access control
- ✅ **Validation**: Comprehensive business rules and input validation
- ✅ **Documentation**: Auto-generated API docs with Swagger
- ✅ **Database Design**: Normalized schema with proper relationships
- ✅ **Scalability**: Built on NestJS framework with TypeScript
- ✅ **Testing Ready**: Jest configuration and test structure in place

The codebase totals approximately **992 lines** of TypeScript code across the core modules, demonstrating a focused and efficient implementation of essential features for event management and booking.
