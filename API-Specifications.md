# Lunch Booking Backend

## Path Table

| Method | Path | Description |
| --- | --- | --- |
| 🟧 POST | [/login/register](#postloginregister) | New User Creation |
| 🟧 POST | [/login](#postlogin) | Login |
| 🟧 POST | [/login/check/username/subhrodip.mohanta@subho.xyz](#postlogincheckusernamesubhrodipmohantasubhoxyz) | Login Check Username |
| 🟧 POST | [/login/check/phone/9830098300](#postlogincheckphone9830098300) | Login Check Phone |
| 🟦 PUT | [/login/otp/validate](#putloginotpvalidate) | OTP Validate HEADER CHANGE |
| 🟧 POST | [/login/otp/resend](#postloginotpresend) | OTP Resend |
| 🟧 POST | [/login/forget](#postloginforget) | Forget Password Initiate |
| 🟧 POST | [/login/forget/new](#postloginforgetnew) | Forget Password Update New Password |
| 🟧 POST | [/login/passwd](#postloginpasswd) | Change New Password |
| 🟧 POST | [/meal/create](#postmealcreate) | Create Meal |
| 🟩 GET | [/booking](#getbooking) | Fetch Previous User Bookings |
| 🟩 GET | [/meal/true](#getmealtrue) | Fetch All Upcoming Meals |
| 🟩 GET | [/meal](#getmeal) | Show Upcoming Meal Options |
| 🟧 POST | [/booking/create/22](#postbookingcreate22) | Create Booking |
| 🟦 PUT | [/booking/avail/37](#putbookingavail37) | Avail Booking |
| 🟥 DELETE | [/booking/35](#deletebooking35) | Cancel Booking |
| 🟩 GET | [/booking/2022-12-23](#getbooking2022-12-23) | ALL Bookings for Date |
| 🟦 PUT | [/booking/pickup/18](#putbookingpickup18) | Avail Extra Meal |
| 🟩 GET | [/meal/false](#getmealfalse) | Fetch All Previous Meals |
| 🟦 PUT | [/meal/activate/11](#putmealactivate11) | Activate Meal |
| 🟥 DELETE | [/meal/activate/11](#deletemealactivate11) | Deactivate Meal |
| 🟦 PUT | [/meal/lock/11](#putmeallock11) | Lock Meal |
| 🟥 DELETE | [/meal/lock/11](#deletemeallock11) | Unlock Meal |
| 🟦 PUT | [/meal/ready/11](#putmealready11) | Ready Meal |
| 🟥 DELETE | [/meal/ready/11](#deletemealready11) | UnReady Meal |
| 🟩 GET | [/meal/available](#getmealavailable) | Fetch All Available Meals |
| 🟩 GET | [/meal/count/1](#getmealcount1) | Fetch Meal Count By Date |

## Reference Table

| Name | Path | Description |
| --- | --- | --- |
| noauthAuth | [#/components/securitySchemes/noauthAuth](#componentssecurityschemesnoauthauth) | 🔓 No Authentication  |
| bearerAuth | [#/components/securitySchemes/bearerAuth](#componentssecurityschemesbearerauth) | 🔒 Bearer Token Authentication |

## Path Details

***

### [POST]`/login/register`

- Summary  
New User Creation

- Security 🔓 
[No Auth](#componentssecurityschemesnoauthauth)

#### Request Body

- application/json

```ts
{
    "emailId": "subhrodip.mohanta@subho.xyz",
    "password": "12345678",
    "firstName": "Subhrodip",
    "lastName": "Mohanta",
    "mobile": "9830098300"
}
```
| JSON Field Name 	| Field Type 	| Necessity 	|                    Description                    	|                Validation                	|
|:---------------:	|:----------:	|:---------:	|:-------------------------------------------------:	|:----------------------------------------:	|
|     emailId     	|   string   	|  required 	| Email ID of the user, this will be used for login 	| Not Blank and Unique and Domain specific 	|
|     password    	|   string   	|  required 	|                password of the user               	|                 Not Blank                	|
|    firstName    	|   string   	|  required 	|               First Name of the User              	|                 Not Blank                	|
|     lastName    	|   string   	|  required 	|               Last Name of the User               	|                 Not Blank                	|
|      mobile     	|   string   	|  optional 	|             Mobile Number of the User             	|                  Unique                  	|

#### Response Body

- `application/json`

```ts
{
    "salt": 3
}
```
| JSON Field Name 	| Field Type 	| Necessity 	|                      Description                     	|           Validation          	|
|:---------------:	|:----------:	|:---------:	|:----------------------------------------------------:	|:-----------------------------:	|
|       salt      	|   number   	|  required 	| This Salt is required when you are verifying the OTP 	| Must be Greater then Zero `0` 	|

#### Responses

- 200 Successful response

`application/json`

***

### [POST]`/login`

- Summary  
Login

- Security 🔓 
[No Auth](#componentssecurityschemesnoauthauth)

#### Request Body

- application/json

```ts
{
    "jwtToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c",
    "user": {
        "id": 23,
        "firstName": "John",
        "lastName": "Doe",
        "emailId": "john.doe@subho.xyz",
        "mobile": "9830098300",
        "lastLogin": 1668698320470
    }
}
```
| JSON Field Name 	| Field Type 	| Necessity 	|                   Description                   	| Validation 	|
|:---------------:	|:----------:	|:---------:	|:-----------------------------------------------:	|:----------:	|
|     jwtToken    	|   string   	|  required 	| JSON Web Token containing the login information 	|  Not Blank 	|
|       user      	|   object   	|  required 	|               Password of the user              	|  Not Blank 	|
|        id       	|   number   	|  required 	|     Internal User ID for the logged in user     	|  Not Blank 	|
|    firstName    	|   string   	|  required 	|              First Name of the User             	|  Not Blank 	|
|     lastName    	|   string   	|  required 	|              Last Name of the User              	|  Not Blank 	|
|     emailId     	|   string   	|  required 	|         Email ID or Login ID of the User        	|  Not Blank 	|
|      mobile     	|   string   	|  optional 	|            Mobile Number of the User            	|            	|
|    lastLogin    	|   number   	|  required 	|    Epoch Milliseconds of the last Login Time    	|  Not Blank 	|

#### Response Body

- application/json

```ts
{
    "username": "subhrodip.mohanta@subho.xyz",
    "password": "12345678"
}
```

#### Responses

- 200 Successful response

`application/json`

***

### [POST]`/login/check/username/`subhrodip.mohanta@subho.xyz

- Summary  
Login Check Username

- Security 🔓 
[No Auth](#componentssecurityschemesnoauthauth)

#### Responses

- 200 Successful response

`application/json`

***

### [POST]`/login/check/phone/`9830098300

- Summary  
Login Check Phone

- Security 🔓 
[No Auth](#componentssecurityschemesnoauthauth)

#### Responses

- 200 Successful response

`application/json`

***

### [PUT]`/login/otp/validate`

- Summary  
OTP Validate HEADER CHANGE

- Security 🔓 
[No Auth](#componentssecurityschemesnoauthauth)

#### Headers

```ts
x-otp-validate-forget?: boolean
```

#### RequestBody

- application/json

```ts
{
    "salt": 1,
    "otp": 123456
}
```

#### Request Body

- application/json

```ts
{
    "jwtToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c",
    "user": {
        "id": 23,
        "firstName": "John",
        "lastName": "Doe",
        "emailId": "john.doe@subho.xyz",
        "mobile": "9830098300",
        "lastLogin": 1668698320470
    }
}
```
| JSON Field Name 	| Field Type 	| Necessity 	|                   Description                   	| Validation 	|
|:---------------:	|:----------:	|:---------:	|:-----------------------------------------------:	|:----------:	|
|     jwtToken    	|   string   	|  required 	| JSON Web Token containing the login information 	|  Not Blank 	|
|       user      	|   object   	|  required 	|               Password of the user              	|  Not Blank 	|
|        id       	|   number   	|  required 	|     Internal User ID for the logged in user     	|  Not Blank 	|
|    firstName    	|   string   	|  required 	|              First Name of the User             	|  Not Blank 	|
|     lastName    	|   string   	|  required 	|              Last Name of the User              	|  Not Blank 	|
|     emailId     	|   string   	|  required 	|         Email ID or Login ID of the User        	|  Not Blank 	|
|      mobile     	|   string   	|  optional 	|            Mobile Number of the User            	|            	|
|    lastLogin    	|   number   	|  required 	|    Epoch Milliseconds of the last Login Time    	|  Not Blank 	|

#### Responses

- 200 Successful response

`application/json`

***

### [POST]`/login/otp/resend`

- Summary  
OTP Resend

- Security 🔓 
[No Auth](#componentssecurityschemesnoauthauth)

#### RequestBody

- application/json

```ts
{
    "salt": 1
}
```

#### Responses

- 200 Successful response

`application/json`

***

### [POST]`/login/forget`

- Summary  
Forget Password Initiate

- Security 🔓 
[No Auth](#componentssecurityschemesnoauthauth)

#### RequestBody

- application/json

```ts
{
    "username": "subhrodip.mohanta@subho.xyz"
}
```

#### Responses

- 200 Successful response

`application/json`

***

### [POST]`/login/forget/new`

- Summary  
Forget Password Update New Password

- Security 🔓 
[No Auth](#componentssecurityschemesnoauthauth)

#### RequestBody

- application/json

```ts
{
    "newPassword": "12345678"
}
```

#### Responses

- 200 Successful response

`application/json`

***

### [POST]`/login/passwd`

- Summary  
Change New Password

- Security 🔒 
[Bearer Token](#componentssecurityschemesbearerauth)

#### RequestBody

- application/json

```ts
{
    "currentPassword": "12345678",
    "updatedPassword": "23456789"
}
```

#### Responses

- 200 Successful response

`application/json`

***

### [POST]`/meal/create`

- Summary  
Create Meal

- Security 🔒 
[Bearer Token](#componentssecurityschemesbearerauth)

#### RequestBody

- application/json

```ts
{
    "name": "Pizza",
    "date": "2022-12-23",
    "mealOptions": [
        {
            "name": "Peri Peri Cheese"
        },
        {
            "name": "Cheese Burst"
        },
        {
            "name": "NonVeg Loaded"
        }
    ]
}
```

#### Responses

- 200 Successful response

`application/json`

***

### [GET]`/booking`

- Summary  
Fetch Previous User Bookings

- Security 🔒 
[Bearer Token](#componentssecurityschemesbearerauth)

#### Parameters(Query)

```ts
prev?: string
```

#### Responses

- 200 Successful response

`application/json`

***

### [GET]`/meal/true`

- Summary  
Fetch All Upcoming Meals

- Security 🔒 
[Bearer Token](#componentssecurityschemesbearerauth)

#### Responses

- 200 Successful response

`application/json`

***

### [GET]`/meal`

- Summary  
Show Upcoming Meal Options

- Security 🔒 
[Bearer Token](#componentssecurityschemesbearerauth)

#### Responses

- 200 Successful response

`application/json`

***

### [POST]`/booking/create/`22

- Summary  
Create Booking

- Security 🔒 
[Bearer Token](#componentssecurityschemesbearerauth)

#### Responses

- 200 Successful response

`application/json`

***

### [PUT]`/booking/avail/`37

- Summary  
Avail Booking

- Security 🔒 
[Bearer Token](#componentssecurityschemesbearerauth)

#### Responses

- 200 Successful response

`application/json`

***

### [DELETE]`/booking/`35

- Summary  
Cancel Booking

- Security 🔒 
[Bearer Token](#componentssecurityschemesbearerauth)

#### Responses

- 200 Successful response

`application/json`

***

### [GET]`/booking/`2022-12-23

- Summary  
ALL Bookings for Date

- Security 🔒 
[Bearer Token](#componentssecurityschemesbearerauth)

#### Responses

- 200 Successful response

`application/json`

***

### [PUT]`/booking/pickup/`18

- Summary  
Avail Extra Meal

- Security 🔒 
[Bearer Token](#componentssecurityschemesbearerauth)

#### Responses

- 200 Successful response

`application/json`

***

### [GET]`/meal/`false

- Summary  
Fetch All Previous Meals

- Security 🔒 
[Bearer Token](#componentssecurityschemesbearerauth)

#### Responses

- 200 Successful response

`application/json`

***

### [PUT]`/meal/activate/`11

- Summary  
Activate Meal

- Security 🔒 
[Bearer Token](#componentssecurityschemesbearerauth)

#### Responses

- 200 Successful response

`application/json`

***

### [DELETE]`/meal/activate/`11

- Summary  
Deactivate Meal

- Security 🔒 
[Bearer Token](#componentssecurityschemesbearerauth)

#### Responses

- 200 Successful response

`application/json`

***

### [PUT]`/meal/lock/`11

- Summary  
Lock Meal

- Security 🔒 
[Bearer Token](#componentssecurityschemesbearerauth)

#### Responses

- 200 Successful response

`application/json`

***

### [DELETE]`/meal/lock/`11

- Summary  
Unlock Meal

- Security 🔒 
[Bearer Token](#componentssecurityschemesbearerauth)

#### Responses

- 200 Successful response

`application/json`

***

### [PUT]`/meal/ready/`11

- Summary  
Ready Meal

- Security 🔒 
[Bearer Token](#componentssecurityschemesbearerauth)

#### Responses

- 200 Successful response

`application/json`

***

### [DELETE]`/meal/ready/`11

- Summary  
UnReady Meal

- Security 🔒 
[Bearer Token](#componentssecurityschemesbearerauth)

#### Responses

- 200 Successful response

`application/json`

***

### [GET]`/meal/available`

- Summary  
Fetch All Available Meals

- Security 🔒 
[Bearer Token](#componentssecurityschemesbearerauth)

#### Responses

- 200 Successful response

`application/json`

***

### [GET]`/meal/count/`1

- Summary  
Fetch Meal Count By Date

- Security 🔒 
[Bearer Token](#componentssecurityschemesbearerauth)

#### Response Body

- `application/json`

```ts
{
    "mealOptionCountWithId": {
        "1": {
            "redeemed": 0,
            "available": 0,
            "total": 0
        },
        "2": {
            "redeemed": 0,
            "available": 0,
            "total": 0
        }
    }
}
```

#### Responses

- 200 Successful response

`application/json`

***

## References

### Error Response Body

```ts
{
    "message": "Email ID already exists",
    "timestamp": 1668688031617
}
```
| JSON Field Name 	| Field Type 	| Necessity 	|                     Description                     	|
|:---------------:	|:----------:	|:---------:	|:---------------------------------------------------:	|
|     message     	|   string   	|  required 	|             User Friendly Error Message             	|
|    timestamp    	|   number   	|  required 	| Epoch Milliseconds timestamp of the error generated 	|

### #/components/securitySchemes/noauthAuth

```ts
{
  "type": "http",
  "scheme": "noauth"
}
```

### #/components/securitySchemes/bearerAuth

```ts
{
  "type": "http",
  "scheme": "bearer"
}
```