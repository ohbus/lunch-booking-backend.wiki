
# 🍽️ Lunch Booking System: API Specifications

This document provides a detailed overview of the REST API for the Lunch Booking System.

##  Authentication

The API uses two authentication schemes:

*   **🔓 No Auth:** These endpoints do not require an authentication token.
*   **🔒 Bearer Token:** These endpoints require a `Bearer` token in the `Authorization` header.

## Error Response Body

All error responses will have the following structure:

```json
{
    "message": "A user-friendly error message.",
    "timestamp": 1668688031617
}
```

| Field Name  | Type   | Description                               |
| :---------- | :----- | :---------------------------------------- |
| `message`   | String | A user-friendly error message.            |
| `timestamp` | Number | The epoch milliseconds timestamp of the error. |

---

## 👤 User & Authentication

### `POST /api/v1/register`

*   **Description:** Creates a new user account.
*   **Security:** 🔓 No Auth

**Request Body** (`application/json`)

```json
{
    "emailId": "user@example.com",
    "password": "password123",
    "firstName": "John",
    "lastName": "Doe",
    "mobile": "1234567890"
}
```

**Response Body** (`application/json`)

```json
{
    "salt": 12345
}
```

### `POST /api/v1/login`

*   **Description:** Authenticates a user and returns a JWT token.
*   **Security:** 🔓 No Auth

**Request Body** (`application/json`)

```json
{
    "username": "user@example.com",
    "password": "password123"
}
```

**Response Body** (`application/json`)

```json
{
    "jwtToken": "your.jwt.token",
    "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Doe",
        "emailId": "user@example.com",
        "mobile": "1234567890",
        "lastLogin": 1668698320470
    }
}
```

### `POST /api/v1/login/exists/user/{username}`

*   **Description:** Checks if a username (email) exists.
*   **Security:** 🔓 No Auth

**Response Body** (`application/json`)

```json
{
    "found": true
}
```

### `POST /api/v1/login/exists/phone/{phone}`

*   **Description:** Checks if a phone number exists.
*   **Security:** 🔓 No Auth

**Response Body** (`application/json`)

```json
{
    "found": true
}
```

### `PUT /api/v1/login/otp/validate`

*   **Description:** Validates an OTP for login or password reset.
*   **Security:** 🔓 No Auth

**Headers**

*   `x-otp-validate-forget` (Boolean, optional): Set to `true` if validating for a password reset.

**Request Body** (`application/json`)

```json
{
    "salt": 12345,
    "otp": 123456
}
```

**Response Body** (`application/json`)

```json
{
    "jwtToken": "your.jwt.token",
    "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Doe",
        "emailId": "user@example.com",
        "mobile": "1234567890",
        "lastLogin": 1668698320470
    }
}
```

### `POST /api/v1/login/otp/resend`

*   **Description:** Resends an OTP.
*   **Security:** 🔓 No Auth

**Request Body** (`application/json`)

```json
{
    "salt": 12345
}
```

### `POST /api/v1/login/password/forget`

*   **Description:** Initiates the forget password flow.
*   **Security:** 🔓 No Auth

**Request Body** (`application/json`)

```json
{
    "username": "user@example.com"
}
```

**Response Body** (`application/json`)

```json
{
    "salt": 12345
}
```

### `POST /api/v1/login/password/forget/new`

*   **Description:** Sets a new password after a forget password request.
*   **Security:** 🔓 No Auth

**Request Body** (`application/json`)

```json
{
    "newPassword": "newPassword123"
}
```

### `POST /api/v1/login/password/change`

*   **Description:** Changes the password for a logged-in user.
*   **Security:** 🔒 Bearer Token

**Request Body** (`application/json`)

```json
{
    "currentPassword": "password123",
    "updatedPassword": "newPassword123"
}
```

---

## 🍔 Meal Management

### `POST /api/v1/meal`

*   **Description:** Creates a new meal with options.
*   **Security:** 🔒 Bearer Token (Admin or Manager)

**Request Body** (`application/json`)

```json
{
    "name": "Pizza",
    "date": "2023-12-31",
    "mealOptions": [
        {
            "name": "Veg"
        },
        {
            "name": "Non-Veg"
        }
    ]
}
```

**Response Body** (`application/json`)

```json
{
    "id": 1,
    "name": "Pizza",
    "date": "2023-12-31",
    "mealOptions": [
        {
            "id": 1,
            "name": "Veg",
            "count": 0
        },
        {
            "id": 2,
            "name": "Non-Veg",
            "count": 0
        }
    ]
}
```

### `GET /api/v1/meal/all/{today}`

*   **Description:** Fetches all meals. Set `today` to `true` to get only today's meals.
*   **Security:** 🔒 Bearer Token (Admin, Manager, or Caterer)

### `GET /api/v1/meal/user`

*   **Description:** Fetches all meals available for the current user.
*   **Security:** 🔒 Bearer Token

### `GET /api/v1/meal/available`

*   **Description:** Fetches all available meal options for today.
*   **Security:** 🔒 Bearer Token

### `PUT /api/v1/meal/{mealId}/activate`

*   **Description:** Activates a meal.
*   **Security:** 🔒 Bearer Token (Admin or Manager)

### `DELETE /api/v1/meal/{mealId}/activate`

*   **Description:** Deactivates a meal.
*   **Security:** 🔒 Bearer Token (Admin or Manager)

### `PUT /api/v1/meal/{mealId}/lock`

*   **Description:** Locks a meal to prevent new bookings.
*   **Security:** 🔒 Bearer Token (Admin or Manager)

### `DELETE /api/v1/meal/{mealId}/lock`

*   **Description:** Unlocks a meal to allow new bookings.
*   **Security:** 🔒 Bearer Token (Admin or Manager)

### `PUT /api/v1/meal/{mealId}/ready`

*   **Description:** Marks a meal as ready for pickup.
*   **Security:** 🔒 Bearer Token (Admin or Manager)

### `DELETE /api/v1/meal/{mealId}/ready`

*   **Description:** Marks a meal as not ready for pickup.
*   **Security:** 🔒 Bearer Token (Admin or Manager)

### `GET /api/v1/meal/{mealId}/count`

*   **Description:** Fetches the meal count statistics for a specific meal.
*   **Security:** 🔒 Bearer Token (Admin, Manager, or Caterer)

**Response Body** (`application/json`)

```json
{
    "mealOptionCountWithId": {
        "1": {
            "redeemed": 0,
            "available": 10,
            "total": 10
        },
        "2": {
            "redeemed": 0,
            "available": 15,
            "total": 15
        }
    }
}
```

---

## 📅 Booking Management

### `POST /api/v1/booking/meal/{mealOptionId}`

*   **Description:** Creates a booking for a specific meal option.
*   **Security:** 🔒 Bearer Token

**Response Body** (`application/json`)

```json
{
    "bookingId": 123
}
```

### `GET /api/v1/booking/user`

*   **Description:** Fetches the bookings for the current user. Use `?prev=true` to get previous bookings.
*   **Security:** 🔒 Bearer Token

**Response Body** (`application/json`)

```json
[
    {
        "id": 1,
        "firstName": "John",
        "lastName": "Doe",
        "date": "2023-12-31",
        "mealOption": "Veg",
        "mealOptionId": 1,
        "availedAt": null
    }
]
```

### `GET /api/v1/booking/all/{date}`

*   **Description:** Fetches all bookings for a specific date.
*   **Security:** 🔒 Bearer Token (Admin, Manager, or Caterer)

### `PUT /api/v1/booking/{bookingId}/avail`

*   **Description:** Marks a booking as availed.
*   **Security:** 🔒 Bearer Token (Admin, Manager, or Caterer)

### `DELETE /api/v1/booking/{bookingId}`

*   **Description:** Cancels a booking.
*   **Security:** 🔒 Bearer Token

### `PUT /api/v1/booking/pickup/{mealOptionId}`

*   **Description:** Claims an available meal.
*   **Security:** 🔒 Bearer Token
