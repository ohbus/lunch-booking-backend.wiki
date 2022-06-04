## Models

### Booking Display Model
```json
{
  "id": 123,
  "meal_prefernce": "VEG/NON_VEG",
  "dayOfBooking": "YYYY-MM-DD",
  "claimed": false,
  "createdAt": "000000000000",
  "creadtedBy": "hello@subho.xyz",
  "updatedAt": "0000000000000",
  "updatedBy": "hello@subho.xyz"
}
```

### Booking Create Model
```json
{
  "weekOfYear": 52
  "year": 2022
  "SUN": "VEG/NON_VEG",
  "MON": "VEG/NON_VEG",
  "TUE": "VEG/NON_VEG",
  "WED": "VEG/NON_VEG",
  "THU": "VEG/NON_VEG",
  "FRI": "VEG/NON_VEG",
  "SAT": "VEG/NON_VEG",
}
```

### User Model
```json
{
  "id": 123,
  "username": "hello@subho.xyz",
  "meal_prefernce": "VEG/NON_VEG",
  "createdAt": "000000000000",
  "creadtedBy": "hello@subho.xyz",
  "updatedAt": "0000000000000",
  "updatedBy": "hello@subho.xyz"
}
```


## Caterer Endpoints

### `GET` `/bookings/count?year=2022&weekOfYear=52`
Get Bookings Count

#### Response Codes
- 200
- 404
- 500

#### Response Body for `200`
```json
{
  "year": 2022,
  "weekOfYear": 52,
  "meal_count": [
    {
      "day": "SUN"
      "VEG": 10
      "NON_VEG": 10
    },
    {
      "day": "MON"
      "VEG": 10
      "NON_VEG": 10
    },
    {
      "day": "TUE"
      "VEG": 10
      "NON_VEG": 10
    },
    {
      "day": "WED"
      "VEG": 10
      "NON_VEG": 10
    },
    {
      "day": "THU"
      "VEG": 10
      "NON_VEG": 10
    },
    {
      "day": "FRI"
      "VEG": 10
      "NON_VEG": 10
    },
    {
      "day": "SAT"
      "VEG": 10
      "NON_VEG": 10
    }
  ]
}
```


### `POST` `/bookings/scan/{booking_id}` 🔒 
Scan a QR Code

#### Response Codes
- 200
- 404
- 500

#### Response Body for `200`
```json
{
  "id": 123,
  "meal_prefernce": "VEG/NON_VEG",
  "dayOfBooking": "YYYY-MM-DD",
  "claimed": false,
  "createdAt": "000000000000",
  "creadtedBy": "hello@subho.xyz",
  "updatedAt": "0000000000000",
  "updatedBy": "hello@subho.xyz"
}
```


## Employee Endpoints

### `GET` `/bookings/qrcode`
Show QR Code for current day booking

#### Response Codes
- 200
- 204
- 404
- 500

#### Response Body for `200`
```json
{
  "id": 123,
  "meal_prefernce": "VEG/NON_VEG",
  "dayOfBooking": "YYYY-MM-DD",
  "claimed": false,
  "createdAt": "000000000000",
  "creadtedBy": "hello@subho.xyz",
  "updatedAt": "0000000000000",
  "updatedBy": "hello@subho.xyz"
}
```

### `GET` `/bookings?year=2024&weekOfYear=52`
Get Bookings
```json
[
  {
    "id": 123,
    "meal_prefernce": "VEG/NON_VEG",
    "dayOfBooking": "YYYY-MM-DD",
    "claimed": false,
    "createdAt": "000000000000",
    "creadtedBy": "hello@subho.xyz",
    "updatedAt": "0000000000000",
    "updatedBy": "hello@subho.xyz"
  },
  {
    "id": 123,
    "meal_prefernce": "VEG/NON_VEG",
    "dayOfBooking": "YYYY-MM-DD",
    "claimed": false,
    "createdAt": "000000000000",
    "creadtedBy": "hello@subho.xyz",
    "updatedAt": "0000000000000",
    "updatedBy": "hello@subho.xyz"
  },
  {
    "id": 123,
    "meal_prefernce": "VEG/NON_VEG",
    "dayOfBooking": "YYYY-MM-DD",
    "claimed": false,
    "createdAt": "000000000000",
    "creadtedBy": "hello@subho.xyz",
    "updatedAt": "0000000000000",
    "updatedBy": "hello@subho.xyz"
  }
]
```

### `POST` `/bookings`
Make Bookings for a week

#### Request Body
```json
{
  "year": 2022,
  "weekOfYear": 52,
  "meal_count": [
    {
      "day": "SUN"
      "VEG": 10
      "NON_VEG": 10
    },
    {
      "day": "MON"
      "VEG": 10
      "NON_VEG": 10
    },
    {
      "day": "TUE"
      "VEG": 10
      "NON_VEG": 10
    },
    {
      "day": "WED"
      "VEG": 10
      "NON_VEG": 10
    },
    {
      "day": "THU"
      "VEG": 10
      "NON_VEG": 10
    },
    {
      "day": "FRI"
      "VEG": 10
      "NON_VEG": 10
    },
    {
      "day": "SAT"
      "VEG": 10
      "NON_VEG": 10
    }
  ]
}
```

#### Response Codes
- 201
- 404
- 500


### `DELETE` `/bookings/{id}`
Cancel Booking

#### Response Codes
- 200
- 404
- 500
