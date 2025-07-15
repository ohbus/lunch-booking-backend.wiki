# 🍽️ Lunch Booking System: API Specifications

Welcome to the API documentation for the Lunch Booking System. This document provides a comprehensive and detailed overview of all available endpoints, their parameters, and the expected request and response formats.

## 🔐 Authentication

The API uses two authentication schemes:

*   **🔓 No Auth:** These endpoints are publicly accessible and do not require an authentication token.
*   **🔒 Bearer Token:** These endpoints are protected and require a valid JSON Web Token (JWT) to be included in the `Authorization` header as a `Bearer` token.

---

## 🚨 Error Responses

All error responses from the API will conform to a standardized structure to ensure consistent and predictable error handling.

**Standard Error Response Body**

```json
{
  "message": "A clear and descriptive error message.",
  "timestamp": 1678886400000
}
```

| Field       | Type   | Description                               |
| :---------- | :----- | :---------------------------------------- |
| `message`   | String | A user-friendly message explaining the error. |
| `timestamp` | Number | The epoch timestamp (in milliseconds) when the error occurred. |

---

## 👤 User & Authentication Endpoints

This section details the endpoints related to user registration, login, and account management.

### `POST /api/v1/register`

*   **Description:** 🆕 Creates a new user account. An OTP will be sent to the user's email for verification.
*   **Security:** 🔓 No Auth

**Request Body (`application/json`)**

| Field       | Type   | Constraints        | Description                   |
| :---------- | :----- | :----------------- | :---------------------------- |
| `emailId`   | String | required, email    | The user's email address.     |
| `password`  | String | required, 8-32 chars | The user's desired password.  |
| `firstName` | String | required           | The user's first name.        |
| `lastName`  | String | required           | The user's last name.         |
| `mobile`    | String | required, phone    | The user's mobile number.     |

<details>
<summary>Example Request Body</summary>

```json
{
  "emailId": "john.doe@example.com",
  "password": "SecurePassword123",
  "firstName": "John",
  "lastName": "Doe",
  "mobile": "9876543210"
}
```

</details>

**Success Response (`201 Created`)**

| Field  | Type   | Description                                      |
| :----- | :----- | :----------------------------------------------- |
| `salt` | Number | A unique identifier required for OTP verification. |

<details>
<summary>Example Response Body</summary>

```json
{
  "salt": 12345
}
```

</details>

### `POST /api/v1/login`

*   **Description:** 🔑 Authenticates a user and returns a JWT token upon successful login.
*   **Security:** 🔓 No Auth

**Request Body (`application/json`)**

| Field      | Type   | Constraints        | Description               |
| :--------- | :----- | :----------------- | :------------------------ |
| `username` | String | required, email    | The user's email address. |
| `password` | String | required, 8-32 chars | The user's password.      |

<details>
<summary>Example Request Body</summary>

```json
{
  "username": "john.doe@example.com",
  "password": "SecurePassword123"
}
```

</details>

**Success Response (`200 OK`)**

| Field      | Type   | Description                                      |
| :--------- | :----- | :----------------------------------------------- |
| `jwtToken` | String | The JSON Web Token for authenticating subsequent requests. |
| `user`     | Object | An object containing the user's details.         |

<details>
<summary>Example Response Body</summary>

```json
{
  "jwtToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "firstName": "John",
    "lastName": "Doe",
    "emailId": "john.doe@example.com",
    "mobile": "9876543210",
    "lastLogin": 1678886400000
  }
}
```

</details>

### `POST /api/v1/login/exists/user/{username}`

*   **Description:** ✅ Checks if a username (email) is already registered.
*   **Security:** 🔓 No Auth

**Path Parameters**

| Parameter  | Type   | Description               |
| :--------- | :----- | :------------------------ |
| `username` | String | The username (email) to check. |

**Success Response (`200 OK`)**

| Field   | Type    | Description                               |
| :------ | :------ | :---------------------------------------- |
| `found` | Boolean | `true` if the username exists, `false` otherwise. |

<details>
<summary>Example Response Body</summary>

```json
{
  "found": true
}
```

</details>

### `POST /api/v1/login/exists/phone/{phone}`

*   **Description:** 📱 Checks if a phone number is already registered.
*   **Security:** 🔓 No Auth

**Path Parameters**

| Parameter | Type   | Description               |
| :-------- | :----- | :------------------------ |
| `phone`   | String | The phone number to check. |

**Success Response (`200 OK`)**

| Field   | Type    | Description                               |
| :------ | :------ | :---------------------------------------- |
| `found` | Boolean | `true` if the phone number exists, `false` otherwise. |

<details>
<summary>Example Response Body</summary>

```json
{
  "found": true
}
```

</details>

### `PUT /api/v1/login/otp/validate`

*   **Description:** 🔐 Validates an OTP for account verification or password reset.
*   **Security:** 🔓 No Auth

**Headers**

| Header                  | Type    | Description                               |
| :---------------------- | :------ | :---------------------------------------- |
| `x-otp-validate-forget` | Boolean | Set to `true` if the OTP is for a password reset. |

**Request Body (`application/json`)**

| Field  | Type   | Constraints | Description                               |
| :----- | :----- | :---------- | :---------------------------------------- |
| `salt` | Number | required    | The salt returned during registration or password reset. |
| `otp`  | Number | required, 6 digits | The 6-digit One-Time Password.        |

<details>
<summary>Example Request Body</summary>

```json
{
  "salt": 12345,
  "otp": 123456
}
```

</details>

**Success Response (`200 OK`)**

*   Returns the same response body as the `POST /api/v1/login` endpoint.

### `POST /api/v1/login/otp/resend`

*   **Description:** 🔁 Resends an OTP to the user's email.
*   **Security:** 🔓 No Auth

**Request Body (`application/json`)**

| Field  | Type   | Constraints | Description                               |
| :----- | :----- | :---------- | :---------------------------------------- |
| `salt` | Number | required    | The salt returned during registration or password reset. |

<details>
<summary>Example Request Body</summary>

```json
{
  "salt": 12345
}
```

</details>

**Success Response (`200 OK`)**

*   Returns a new salt for the resent OTP.

<details>
<summary>Example Response Body</summary>

```json
{
  "salt": 54321
}
```

</details>

### `POST /api/v1/login/password/forget`

*   **Description:** ❓ Initiates the password reset process. An OTP will be sent to the user's email.
*   **Security:** 🔓 No Auth

**Request Body (`application/json`)**

| Field      | Type   | Constraints     | Description               |
| :--------- | :----- | :-------------- | :------------------------ |
| `username` | String | required, email | The user's email address. |

<details>
<summary>Example Request Body</summary>

```json
{
  "username": "john.doe@example.com"
}
```

</details>

**Success Response (`200 OK`)**

*   Returns a salt for the password reset OTP.

<details>
<summary>Example Response Body</summary>

```json
{
  "salt": 67890
}
```

</details>

### `POST /api/v1/login/password/forget/new`

*   **Description:** 🔑 Sets a new password after a successful password reset OTP validation.
*   **Security:** 🔓 No Auth

**Request Body (`application/json`)**

| Field         | Type   | Constraints        | Description            |
| :------------ | :----- | :----------------- | :--------------------- |
| `newPassword` | String | required, 8-32 chars | The new password.      |

<details>
<summary>Example Request Body</summary>

```json
{
  "newPassword": "NewSecurePassword123"
}
```

</details>

**Success Response (`204 No Content`)**

*   The response will have an empty body.

### `POST /api/v1/login/password/change`

*   **Description:** 🔒 Allows a logged-in user to change their password.
*   **Security:** 🔒 Bearer Token

**Request Body (`application/json`)**

| Field             | Type   | Constraints        | Description               |
| :---------------- | :----- | :----------------- | :------------------------ |
| `currentPassword` | String | required, 8-32 chars | The user's current password. |
| `updatedPassword` | String | required, 8-32 chars | The user's new password.    |

<details>
<summary>Example Request Body</summary>

```json
{
  "currentPassword": "SecurePassword123",
  "updatedPassword": "NewerSecurePassword123"
}
```

</details>

**Success Response (`204 No Content`)**

*   The response will have an empty body.

---

## 🍔 Meal Management Endpoints

This section details the endpoints for creating, managing, and viewing meals.

### `POST /api/v1/meal`

*   **Description:** ➕ Creates a new meal with its options.
*   **Security:** 🔒 Bearer Token (Requires `ADMIN` or `MANAGER` role)

**Request Body (`application/json`)**

| Field         | Type   | Constraints | Description                               |
| :------------ | :----- | :---------- | :---------------------------------------- |
| `name`        | String | required    | The name of the meal (e.g., "Pizza", "Burger"). |
| `date`        | String | required, `YYYY-MM-DD` | The date for which the meal is available. |
| `mealOptions` | Array  | required, min 1 | An array of meal options.                 |

<details>
<summary>Example Request Body</summary>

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

</details>

**Success Response (`201 Created`)**

*   Returns the created meal object with its options.

<details>
<summary>Example Response Body</summary>

```json
{
  "id": 1,
  "name": "Pizza",
  "date": "2023-12-31",
  "activatedAt": null,
  "lockedAt": null,
  "readyAt": null,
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

</details>

### `GET /api/v1/meal/all/{today}`

*   **Description:** 📄 Fetches all meals.
*   **Security:** 🔒 Bearer Token (Requires `ADMIN`, `MANAGER`, or `CATERER` role)

**Path Parameters**

| Parameter | Type    | Description                               |
| :-------- | :------ | :---------------------------------------- |
| `today`   | Boolean | Set to `true` to fetch only today's meals. |

**Success Response (`200 OK`)**

*   Returns an array of meal objects.

### `GET /api/v1/meal/user`

*   **Description:** 🍽️ Fetches all meals available for the currently logged-in user.
*   **Security:** 🔒 Bearer Token

**Success Response (`200 OK`)**

*   Returns an array of meal objects.

### `GET /api/v1/meal/available`

*   **Description:** ✅ Fetches all available meal options for the current day.
*   **Security:** 🔒 Bearer Token

**Success Response (`200 OK`)**

*   Returns an array of available meal option objects.

<details>
<summary>Example Response Body</summary>

```json
[
  {
    "id": 1,
    "date": "2023-12-31",
    "mealOptionId": 1,
    "mealOptionName": "Veg",
    "count": 10
  }
]
```

</details>

### `PUT /api/v1/meal/{mealId}/activate`

*   **Description:** ▶️ Activates a meal, making it available for booking.
*   **Security:** 🔒 Bearer Token (Requires `ADMIN` or `MANAGER` role)

**Path Parameters**

| Parameter | Type   | Description            |
| :-------- | :----- | :--------------------- |
| `mealId`  | Number | The ID of the meal to activate. |

**Success Response (`200 OK`)**

*   Returns the updated meal object.

### `DELETE /api/v1/meal/{mealId}/activate`

*   **Description:** ⏸️ Deactivates a meal.
*   **Security:** 🔒 Bearer Token (Requires `ADMIN` or `MANAGER` role)

**Path Parameters**

| Parameter | Type   | Description              |
| :-------- | :----- | :----------------------- |
| `mealId`  | Number | The ID of the meal to deactivate. |

**Success Response (`200 OK`)**

*   Returns the updated meal object.

### `PUT /api/v1/meal/{mealId}/lock`

*   **Description:** 🔒 Locks a meal, preventing any new bookings.
*   **Security:** 🔒 Bearer Token (Requires `ADMIN` or `MANAGER` role)

**Path Parameters**

| Parameter | Type   | Description          |
| :-------- | :----- | :------------------- |
| `mealId`  | Number | The ID of the meal to lock. |

**Success Response (`200 OK`)**

*   Returns the updated meal object.

### `DELETE /api/v1/meal/{mealId}/lock`

*   **Description:** 🔓 Unlocks a meal, allowing new bookings.
*   **Security:** 🔒 Bearer Token (Requires `ADMIN` or `MANAGER` role)

**Path Parameters**

| Parameter | Type   | Description            |
| :-------- | :----- | :--------------------- |
| `mealId`  | Number | The ID of the meal to unlock. |

**Success Response (`200 OK`)**

*   Returns the updated meal object.

### `PUT /api/v1/meal/{mealId}/ready`

*   **Description:** ✅ Marks a meal as ready for pickup.
*   **Security:** 🔒 Bearer Token (Requires `ADMIN` or `MANAGER` role)

**Path Parameters**

| Parameter | Type   | Description                 |
| :-------- | :----- | :-------------------------- |
| `mealId`  | Number | The ID of the meal to mark as ready. |

**Success Response (`200 OK`)**

*   Returns the updated meal object.

### `DELETE /api/v1/meal/{mealId}/ready`

*   **Description:** ❌ Marks a meal as not ready for pickup.
*   **Security:** 🔒 Bearer Token (Requires `ADMIN` or `MANAGER` role)

**Path Parameters**

| Parameter | Type   | Description                     |
| :-------- | :----- | :------------------------------ |
| `mealId`  | Number | The ID of the meal to mark as not ready. |

**Success Response (`200 OK`)**

*   Returns the updated meal object.

### `GET /api/v1/meal/{mealId}/count`

*   **Description:** 📊 Fetches the booking statistics for a specific meal.
*   **Security:** 🔒 Bearer Token (Requires `ADMIN`, `MANAGER`, or `CATERER` role)

**Path Parameters**

| Parameter | Type   | Description            |
| :-------- | :----- | :--------------------- |
| `mealId`  | Number | The ID of the meal to get statistics for. |

**Success Response (`200 OK`)**

*   Returns an object with meal option counts.

<details>
<summary>Example Response Body</summary>

```json
{
  "mealOptionCountWithId": {
    "1": {
      "redeemed": 5,
      "available": 5,
      "total": 10
    },
    "2": {
      "redeemed": 10,
      "available": 5,
      "total": 15
    }
  }
}
```

</details>

---

## 📅 Booking Management Endpoints

This section details the endpoints for creating, managing, and viewing bookings.

### `POST /api/v1/booking/meal/{mealOptionId}`

*   **Description:** ➕ Creates a new booking for a specific meal option.
*   **Security:** 🔒 Bearer Token

**Path Parameters**

| Parameter      | Type   | Description                     |
| :------------- | :----- | :------------------------------ |
| `mealOptionId` | Number | The ID of the meal option to book. |

**Success Response (`201 Created`)**

| Field       | Type   | Description            |
| :---------- | :----- | :--------------------- |
| `bookingId` | Number | The ID of the created booking. |

<details>
<summary>Example Response Body</summary>

```json
{
  "bookingId": 123
}
```

</details>

### `GET /api/v1/booking/user`

*   **Description:** 📄 Fetches the bookings for the currently logged-in user.
*   **Security:** 🔒 Bearer Token

**Query Parameters**

| Parameter | Type    | Description                               |
| :-------- | :------ | :---------------------------------------- |
| `prev`    | Boolean | Set to `true` to fetch previous bookings. |

**Success Response (`200 OK`)**

*   Returns an array of booking objects.

<details>
<summary>Example Response Body</summary>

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

</details>

### `GET /api/v1/booking/all/{date}`

*   **Description:** 📄 Fetches all bookings for a specific date.
*   **Security:** 🔒 Bearer Token (Requires `ADMIN`, `MANAGER`, or `CATERER` role)

**Path Parameters**

| Parameter | Type   | Description            |
| :-------- | :----- | :--------------------- |
| `date`    | String, `YYYY-MM-DD` | The date to fetch bookings for. |

**Success Response (`200 OK`)**

*   Returns an array of booking objects.

### `PUT /api/v1/booking/{bookingId}/avail`

*   **Description:** ✅ Marks a booking as availed (i.e., the user has picked up their meal).
*   **Security:** 🔒 Bearer Token (Requires `ADMIN`, `MANAGER`, or `CATERER` role)

**Path Parameters**

| Parameter   | Type   | Description            |
| :---------- | :----- | :--------------------- |
| `bookingId` | Number | The ID of the booking to mark as availed. |

**Success Response (`200 OK`)**

*   Returns the updated booking object.

### `DELETE /api/v1/booking/{bookingId}`

*   **Description:** ❌ Cancels a booking.
*   **Security:** 🔒 Bearer Token

**Path Parameters**

| Parameter   | Type   | Description            |
| :---------- | :----- | :--------------------- |
| `bookingId` | Number | The ID of the booking to cancel. |

**Success Response (`204 No Content`)**

*   The response will have an empty body.

### `PUT /api/v1/booking/pickup/{mealOptionId}`

*   **Description:** 🙋 Claims an available meal that was not pre-booked.
*   **Security:** 🔒 Bearer Token

**Path Parameters**

| Parameter      | Type   | Description                     |
| :------------- | :----- | :------------------------------ |
| `mealOptionId` | Number | The ID of the meal option to claim. |

**Success Response (`200 OK`)**

*   Returns the created booking object.