# Naming Conventions

!!! info "Guideline Metadata"
    **Version**: 1.0.0
    **Last Modified**: 2025-01-19T00:00:00Z
    **Category**: Core Guidelines
    **Priority**: Critical

Standardized naming patterns across all projects and technologies.

## General Rules

### Universal Principles
1. **Descriptive over Short** - `getUserById()` not `getUser()`
2. **No Abbreviations** - `usersManager` not `usrMgr` (accepted: names the platform uses — `args` for parsed CLI arguments, `id`, `url`, `html`, `css`, `json`)
3. **Consistent Language** - All names in English
4. **No Magic Numbers** - Use named constants

### Casing Standards
- **camelCase**: Variables, functions, methods
- **PascalCase**: Classes, interfaces, components, types
- **kebab-case**: Files, URLs, CSS classes
- **SCREAMING_SNAKE_CASE**: Constants, environment variables
- **snake_case**: Database tables, columns

## Files and Folders

### File Naming
```
# Good
users-provider.ts
orders-manager.ts
payments-service.ts
user-profile.component.svelte

# Bad
UsersProvider.ts
orderMgr.ts
payment_service.ts
```

### Folder Structure
```
src/
├── providers/
├── managers/
├── io/
├── models/
├── mappers/
├── helpers/
├── constants/
└── types/
```

## Functions and Methods

### Naming Patterns
```typescript
// CRUD Operations
getUserById(id: string)
createUser(userData: CreateUserRequest)
updateUser(id: string, changes: UpdateUserRequest)
deleteUser(id: string)

// Boolean Functions
isValid(data: unknown): boolean
hasPermission(user: User, action: string): boolean
canAccess(resource: Resource): boolean
// a should* option may narrow the "yes" with a list: true = all, ['writeText'] = only these
shouldFail?: boolean | ClipboardApiName[]

// Async Functions — the Promise says async; no Async suffix
async getUsers(): Promise<User[]>
async saveUser(user: User): Promise<void>

// Validation
validateEmail(email: string): ValidationResult
validatePassword(password: string): ValidationResult

// Transformation
mapUserToDto(user: User): UserDto
parseUserInput(input: string): ParsedUser
```

### Function Categories
- **get**: Return data to the caller, business level (sync or async — the type says which)
- **fetch**: A hand-written raw transport call (third-party API, socket), returns what the source sends. Code generated from database functions keeps the database name in every layer (`get_users` → `getUsers`)
- **load**: Bring something in and keep it — fill a table / store / page, lazy-import a module; called for the side effect
- **create/add**: Create new entities
- **update/modify**: Change existing entities
- **delete/remove**: Remove entities
- **check**: Inspect current state, return verdict (boolean or detail). Read-only, no mutation. Distinct from _validate_, _verify_, and _is/has/can_ predicates
- **validate**: Gate input at a boundary — assert input shape, throw or return errors
- **verify**: Assert a postcondition or check a claim made elsewhere
- **ensure**: Idempotent upsert — create if missing, return the thing
- **parse**: Convert data formats
- **map**: Transform data structures
- **calculate**: Perform computations
- **generate**: Create derived data

## Variables

### Descriptive Names
```typescript
// Good
const userAccountBalance = 150.50;
const isUserLoggedIn = checkAuth();
const maxRetryAttempts = 3;

// Bad
const balance = 150.50;
const loggedIn = checkAuth();
const max = 3;
```

### Collection Names
```typescript
// Arrays/Lists
const users = []; // plural
const userList = []; // explicit list
const activeUsers = []; // descriptive

// Maps/Objects
const userById = new Map();
const configByEnvironment = {};

// Sets
const uniqueUserIds = new Set();
const visitedPages = new Set();
```

## Classes and Interfaces

### Classes
```typescript
// Service classes
class UsersProvider {}
class OrdersManager {}
class PaymentsService {}

// Providers: natural plural for entity collections,
// singular for a single external system
class SongsProvider {}       // NOT SongProvider
class TemplatesProvider {}   // NOT TemplateProvider
class EmailProvider {}       // one system → singular

// Model classes
class User {}
class Order {}
class PaymentRequest {}

// Helper classes
class DateHelpers {}
class ValidationHelpers {}
class CryptoHelpers {}
```

### Interfaces
```typescript
// Data contracts
interface User {}
interface CreateUserRequest {}
interface UserResponse {}

// Behavior contracts
interface UsersProvider {}
interface PaymentGateway {}
interface Logger {}

// Configuration
interface DatabaseConfig {}
interface ApiSettings {}
```

## Database Naming

### Tables
```sql
-- Use singular, snake_case
users
user_accounts
order_items
payment_transactions

-- Not plural or camelCase
user -- singular
userAccounts -- camelCase
```

### Columns
```sql
-- Descriptive, snake_case
user_id
email_address
created_at
updated_at
is_active
account_balance

-- Foreign keys with table prefix
user_id (references users.id)
order_id (references orders.id)
```

### Indexes
```sql
-- Pattern: idx_table_column(s)
idx_users_email
idx_orders_user_id_created_at
idx_payments_status_date
```

## Constants and Enums

### Constants
```typescript
// Application constants
const MAX_LOGIN_ATTEMPTS = 3;
const DEFAULT_PAGE_SIZE = 20;
const API_BASE_URL = 'https://api.example.com';

// Error messages
const ERROR_USER_NOT_FOUND = 'User not found';
const ERROR_INVALID_CREDENTIALS = 'Invalid credentials';
```

### Enums
```typescript
// Status enums
enum UserStatus {
    Active = 'active',
    Inactive = 'inactive',
    Suspended = 'suspended'
}

// Action enums
enum PaymentAction {
    Charge = 'charge',
    Refund = 'refund',
    Authorize = 'authorize'
}
```

## Component Naming (Svelte/React)

### Component Files
```
// PascalCase.svelte
UserProfile.svelte
OrderSummary.svelte
PaymentForm.svelte

// Page components
UserDashboard.svelte
OrderHistory.svelte
```

### Component Properties
```typescript
// Props use camelCase
interface UserProfileProps {
    userId: string;
    showActions: boolean;
    onUserUpdate: (user: User) => void;
}
```

## API Naming

### Endpoints
```
// RESTful patterns
GET    /api/users           # Get all users
GET    /api/users/{id}      # Get specific user
POST   /api/users           # Create user
PUT    /api/users/{id}      # Update user
DELETE /api/users/{id}      # Delete user

// Action endpoints
POST   /api/users/{id}/activate
POST   /api/orders/{id}/cancel
POST   /api/payments/{id}/refund
```

### Request/Response Types
```typescript
// Request DTOs
interface CreateUserRequest {}
interface UpdateOrderRequest {}
interface ProcessPaymentRequest {}

// Response DTOs
interface UserResponse {}
interface OrderListResponse {}
interface PaymentStatusResponse {}
```

## Environment Variables

### Naming Pattern
```bash
# Pattern: COMPONENT_PURPOSE_DETAIL
DATABASE_CONNECTION_STRING
API_BASE_URL
REDIS_CACHE_HOST
SMTP_SERVER_HOST
JWT_SECRET_KEY

# Environment specific
DEV_DATABASE_URL
PROD_DATABASE_URL
TEST_API_KEY
```

## Test Files

### Test File Names
```
# Pattern: [component].test.[ext]
users-provider.test.ts
orders-manager.test.ts
payments-service.test.ts

# Integration tests
user-api.integration.test.ts
payment-flow.e2e.test.ts
```

### Test Function Names
```typescript
describe('UsersProvider', () => {
    describe('getUserById', () => {
        it('should return user when id exists', () => {});
        it('should return null when id does not exist', () => {});
        it('should throw error when id is invalid', () => {});
    });
});
```

## Anti-Patterns to Avoid

### Bad Naming Examples
```typescript
// Too generic
const data = fetchStuff();
const result = doThing();

// Misleading
const getUsersAsync(); // Async suffix — the Promise return type already says it
const user = getUsers(); // Returns array

// Abbreviations
const usrMgr = new UsersManager();
const btnClk = handleClick;

// Inconsistent
const user_id = 1; // mixing snake_case in camelCase context
const UserID = 2;   // inconsistent casing
```

### Good Alternatives
```typescript
// Specific and clear
const userAccounts = fetchUserAccounts();
const validationResult = validateUserInput();

// Accurate naming
const getUsers(); // sync function
const fetchUsersAsync(); // async function

// Full words
const usersManager = new UsersManager();
const handleButtonClick = handleClick;

// Consistent casing
const userId = 1;
const userAccountId = 2;
```