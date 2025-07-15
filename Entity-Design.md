
### UserLogin Table

| Column Name | Column Definition | Notes |
|---|---|---|
| id | Long - (PK) | |
| username | String (128) - (UNQ) | User's email address |
| password | String | Hashed password |
| salt | String (256) | Salt for password hashing |
| expiredAt | Long | Timestamp when the account expired |
| lockedAt | Long | Timestamp when the account was locked |
| credentialExpiredAt | Long | Timestamp when the credentials expired |
| enabledAt | Long | Timestamp when the account was enabled |
| securedAt | Long | Timestamp when the account was secured |
| currentLogin | Long | Timestamp of the current login |
| lastLogin | Long | Timestamp of the last login |

### UserMetadata Table

| Column Name | Column Definition | Notes |
|---|---|---|
| id | Long - (PK) | |
| firstName | String (50) | |
| lastName | String (50) | |
| emailId | String (100) - (UNQ) | |
| mobile | String (15) - (UNQ) | |
| subscribedAt | Long | Timestamp when the user subscribed |

### Roles Table

| Column Name | Column Definition | Notes |
|---|---|---|
| id | Long - (PK) | |
| role | String (32) - (UNQ) | e.g., ROLE_ADMINISTRATOR, ROLE_MANAGER |

### Permissions Table

| Column Name | Column Definition | Notes |
|---|---|---|
| id | Long - (PK) | |
| name | String (64) - (UNQ) | e.g., CREATE_USER, READ_USER |
| enabled | Boolean | |
| note | String (128) | |

### Meals Table

| Column Name | Column Definition | Notes |
|---|---|---|
| id | Long - (PK) | |
| name | String (30) | |
| date | Date | |
| activatedAt | Long | Timestamp when the meal was activated |
| lockedAt | Long | Timestamp when the meal was locked |
| readyAt | Long | Timestamp when the meal was marked as ready |

### MealOptions Table

| Column Name | Column Definition | Notes |
|---|---|---|
| id | Long - (PK) | |
| name | String (30) | |
| meals_id | Long - (FK to Meals) | |
| count | Integer | |

### Bookings Table

| Column Name | Column Definition | Notes |
|---|---|---|
| id | Long - (PK) | |
| users_id | Long - (FK to UserMetadata) | |
| date | Date | |
| claimedAt | Long | Timestamp when the booking was claimed |
| cancelledAt | Long | Timestamp when the booking was cancelled |
| meal_options_id | Long - (FK to MealOptions) | |

### AvailableBookings Table

| Column Name | Column Definition | Notes |
|---|---|---|
| id | Long - (PK) | |
| date | Date | |
| meal_options_id | Long - (FK to MealOptions) | |
| count | Integer | |

### OtpEntity Table

| Column Name | Column Definition | Notes |
|---|---|---|
| id | Long - (PK) | |
| otp | Integer | |
| userId | Long | |
| sentAt | LocalDateTime | |
| issuesAt | LocalDateTime | |
| verifiedAt | LocalDateTime | |
| resentAt | LocalDateTime | |
| expiresAt | LocalDateTime | |
