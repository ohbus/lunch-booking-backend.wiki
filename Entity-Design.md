## 🍽️ Lunch Booking System: Entity Design

This document provides a detailed overview of the database entities used in the Lunch Booking System.

### 👤 User Management

#### UserLogin Table

This table stores the authentication credentials for each user.

| Column Name | Data Type | Constraints | Notes |
|---|---|---|---|
| `id` | Long | Primary Key | Unique identifier for each user login. |
| `username` | String(128) | Unique | User's email address, used for login. |
| `password` | String | | Hashed password for security. |
| `salt` | String(256) | | Random salt used for password hashing. |
| `expiredAt` | Long | | Timestamp when the user's account is set to expire. |
| `lockedAt` | Long | | Timestamp when the user's account is locked. |
| `credentialExpiredAt` | Long | | Timestamp when the user's credentials (password) expire. |
| `enabledAt` | Long | | Timestamp when the user's account is enabled. |
| `securedAt` | Long | | Timestamp when the user's account is marked as secured. |
| `currentLogin` | Long | | Timestamp of the user's current login. |
| `lastLogin` | Long | | Timestamp of the user's last login. |

#### UserMetadata Table

This table stores the personal information of each user.

| Column Name | Data Type | Constraints | Notes |
|---|---|---|---|
| `id` | Long | Primary Key | Unique identifier for each user. |
| `firstName` | String(50) | | User's first name. |
| `lastName` | String(50) | | User's last name. |
| `emailId` | String(100) | Unique | User's email address. |
| `mobile` | String(15) | Unique | User's mobile phone number. |
| `subscribedAt` | Long | | Timestamp when the user subscribed to the service. |

### 🔐 Access Control

#### Roles Table

This table defines the different user roles in the system.

| Column Name | Data Type | Constraints | Notes |
|---|---|---|---|
| `id` | Long | Primary Key | Unique identifier for each role. |
| `role` | String(32) | Unique | Name of the role (e.g., `ROLE_ADMINISTRATOR`, `ROLE_MANAGER`). |

#### Permissions Table

This table defines the specific permissions that can be assigned to roles.

| Column Name | Data Type | Constraints | Notes |
|---|---|---|---|
| `id` | Long | Primary Key | Unique identifier for each permission. |
| `name` | String(64) | Unique | Name of the permission (e.g., `CREATE_USER`, `READ_USER`). |
| `enabled` | Boolean | | Indicates if the permission is currently active. |
| `note` | String(128) | | A brief description of the permission. |

### 🍔 Meal Management

#### Meals Table

This table stores information about the meals offered.

| Column Name | Data Type | Constraints | Notes |
|---|---|---|---|
| `id` | Long | Primary Key | Unique identifier for each meal. |
| `name` | String(30) | | Name of the meal. |
| `date` | Date | | Date for which the meal is available. |
| `activatedAt` | Long | | Timestamp when the meal is activated for booking. |
| `lockedAt` | Long | | Timestamp when the meal is locked for booking. |
| `readyAt` | Long | | Timestamp when the meal is marked as ready for pickup. |

#### MealOptions Table

This table stores the different options available for each meal (e.g., Veg, Non-Veg).

| Column Name | Data Type | Constraints | Notes |
|---|---|---|---|
| `id` | Long | Primary Key | Unique identifier for each meal option. |
| `name` | String(30) | | Name of the meal option. |
| `meals_id` | Long | Foreign Key | Links to the `Meals` table. |
| `count` | Integer | | The number of available portions for this option. |

### 📅 Booking Management

#### Bookings Table

This table stores the lunch bookings made by users.

| Column Name | Data Type | Constraints | Notes |
|---|---|---|---|
| `id` | Long | Primary Key | Unique identifier for each booking. |
| `users_id` | Long | Foreign Key | Links to the `UserMetadata` table. |
| `date` | Date | | Date of the booking. |
| `claimedAt` | Long | | Timestamp when the user claimed their meal. |
| `cancelledAt` | Long | | Timestamp when the user cancelled their booking. |
| `meal_options_id` | Long | Foreign Key | Links to the `MealOptions` table. |

#### AvailableBookings Table

This table tracks the number of available bookings for each meal option.

| Column Name | Data Type | Constraints | Notes |
|---|---|---|---|
| `id` | Long | Primary Key | Unique identifier for each available booking entry. |
| `date` | Date | | Date of the available booking. |
| `meal_options_id` | Long | Foreign Key | Links to the `MealOptions` table. |
| `count` | Integer | | The number of available bookings for the meal option. |

###  OTP Management

#### OtpEntity Table

This table stores the One-Time Passwords (OTPs) generated for user verification.

| Column Name | Data Type | Constraints | Notes |
|---|---|---|---|
| `id` | Long | Primary Key | Unique identifier for each OTP. |
| `otp` | Integer | | The OTP code. |
| `userId` | Long | | The ID of the user for whom the OTP was generated. |
| `sentAt` | LocalDateTime | | Timestamp when the OTP was sent. |
| `issuesAt` | LocalDateTime | | Timestamp when the OTP was issued. |
| `verifiedAt` | LocalDateTime | | Timestamp when the OTP was successfully verified. |
| `resentAt` | LocalDateTime | | Timestamp when the OTP was resent. |
| `expiresAt` | LocalDateTime | | Timestamp when the OTP will expire. |