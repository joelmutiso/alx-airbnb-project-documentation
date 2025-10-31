# ALX Airbnb - Backend Requirement Specifications

## 1. Introduction

This document provides the detailed technical and functional specifications for the ALX Airbnb Clone backend API. It is intended for backend developers and serves as the primary blueprint for API design and implementation.

All endpoints follow a RESTful design pattern. The base URL for the API is `/api/v1`.

### Global Requirements
* **Authentication:** All endpoints, unless marked "Public," must be protected and require a valid JSON Web Token (JWT) in the `Authorization: Bearer <token>` header.
* **Error Handling:** Error responses must use standard HTTP status codes and return a JSON object with a clear error message (e.g., `{ "error": "Invalid email format" }`).
* **Performance:** All endpoints must respond in < 500ms under average load. Database queries must be optimized, especially for search and filtering.
* **Security:** All passwords must be hashed using `bcrypt`. No sensitive data should be sent in URL parameters. All data in transit must be over HTTPS (in production).

---

## 2. Feature: User Authentication & Management

This feature handles user registration, login, and profile management.

### 2.1. `POST /api/v1/auth/register`
* **Description:** Registers a new user (Guest or Host).
* **Authorization:** Public.
* **Request Body (JSON):**
    ```json
    {
      "first_name": "Jane",
      "last_name": "Doe",
      "email": "jane.doe@example.com",
      "password": "strongPassword123!",
      "phone_number": "123-456-7890",
      "role": "guest"
    }
    ```
* **Validation Rules:**
    * `first_name`: Required, string.
    * `last_name`: Required, string.
    * `email`: Required, valid email format, must be unique in the `Users` table.
    * `password`: Required, string, min 8 characters, at least 1 uppercase, 1 lowercase, 1 number, 1 special character.
    * `role`: Required, must be either `guest` or `host`.
* **Success Response (`201 Created`):**
    ```json
    {
      "user_id": "a1b2c3d4-...",
      "email": "jane.doe@example.com",
      "first_name": "Jane",
      "token": "jwt.token.string"
    }
    ```
* **Error Responses:**
    * `400 Bad Request`: Invalid input (e.g., invalid email, weak password).
    * `409 Conflict`: An account with this email already exists.

### 2.2. `POST /api/v1/auth/login`
* **Description:** Logs in an existing user and returns a JWT.
* **Authorization:** Public.
* **Request Body (JSON):**
    ```json
    {
      "email": "jane.doe@example.com",
      "password": "strongPassword123!"
    }
    ```
* **Validation Rules:**
    * `email`: Required, valid email format.
    * `password`: Required, string.
* **Success Response (`200 OK`):**
    ```json
    {
      "user_id": "a1b2c3d4-...",
      "email": "jane.doe@example.com",
      "token": "jwt.token.string"
    }
    ```
* **Error Responses:**
    * `400 Bad Request`: Missing or invalid fields.
    * `401 Unauthorized`: Invalid email or password.

### 2.3. `GET /api/v1/users/me`
* **Description:** Retrieves the profile for the currently authenticated user.
* **Authorization:** Authenticated User (Guest, Host, or Admin).
* **Request Body:** None.
* **Success Response (`200 OK`):**
    ```json
    {
      "user_id": "a1b2c3d4-...",
      "email": "jane.doe@example.com",
      "first_name": "Jane",
      "last_name": "Doe",
      "phone_number": "123-456-7890",
      "role": "guest",
      "created_at": "2025-01-15T09:30:00Z"
    }
    ```
* **Error Responses:**
    * `401 Unauthorized`: No/invalid JWT provided.

### 2.4. `PUT /api/v1/users/me`
* **Description:** Updates the profile for the currently authenticated user.
* **Authorization:** Authenticated User (Guest, Host, or Admin).
* **Request Body (JSON):** (All fields are optional)
    ```json
    {
      "first_name": "Janet",
      "last_name": "Doe-Smith",
      "phone_number": "987-654-3210"
    }
    ```
* **Validation Rules:**
    * User cannot change their `email` or `role` via this endpoint.
    * `phone_number`: Must be a valid phone number format if provided.
* **Success Response (`200 OK`):**
    * Returns the updated user object (see `GET /api/v1/users/me`).
* **Error Responses:**
    * `400 Bad Request`: Invalid data format.
    * `401 Unauthorized`: No/invalid JWT provided.

---

## 3. Feature: Property Management

This feature allows hosts to create, read, update, and delete property listings.

### 3.1. `POST /api/v1/properties`
* **Description:** Creates a new property listing.
* **Authorization:** Authenticated User (Role: `host`).
* **Request Body (JSON):**
    ```json
    {
      "title": "Cozy Downtown Apartment",
      "description": "A beautiful apartment in the city center.",
      "address": "123 Main St",
      "city": "New York",
      "country": "USA",
      "property_type": "Apartment",
      "price_per_night": 150.00,
      "max_guests": 2,
      "bedrooms": 1,
      "bathrooms": 1
    }
    ```
* **Validation Rules:**
    * All fields are required.
    * `price_per_night`: Must be a positive decimal number.
    * `max_guests`, `bedrooms`, `bathrooms`: Must be positive integers.
* **Success Response (`201 Created`):**
    * Returns the full property object that was created, including the new `property_id` and `host_id`.
* **Error Responses:**
    * `400 Bad Request`: Missing or invalid fields.
    * `401 Unauthorized`: No/invalid JWT provided.
    * `403 Forbidden`: User's role is not `host`.

### 3.2. `GET /api/v1/properties`
* **Description:** Retrieves all properties with optional filtering and pagination.
* **Authorization:** Public.
* **Query Parameters (Optional):**
    * `?location=...` (Searches `city` or `country`)
    * `?min_price=...`
    * `?max_price=...`
    * `?guests=...`
    * `?page=1`
    * `?limit=20`
* **Success Response (`200 OK`):**
    ```json
    {
      "pagination": {
        "total_items": 150,
        "total_pages": 8,
        "current_page": 1,
        "limit": 20
      },
      "data": [
        {
          "property_id": "p1a2b3c4-...",
          "title": "Cozy Downtown Apartment",
          "city": "New York",
          "price_per_night": 150.00,
          "max_guests": 2
        }
        // ... 19 more properties
      ]
    }
    ```
* **Performance:** This endpoint must be highly optimized. Use database indexing on all filterable columns (`city`, `country`, `price_per_night`, `max_guests`). Consider `caching` (e.g., Redis) for common queries.

### 3.3. `GET /api/v1/properties/:propertyId`
* **Description:** Retrieves the full details for a single property.
* **Authorization:** Public.
* **Request Body:** None.
* **Success Response (`200 OK`):**
    * Returns the full property object, including `host_id` (and potentially a nested host info object), `description`, `address`, `amenities`, etc.
* **Error Responses:**
    * `404 Not Found`: No property found with this ID.

### 3.4. `DELETE /api/v1/properties/:propertyId`
* **Description:** Deletes a property listing.
* **Authorization:** Authenticated User (Role: `host` who owns this property) or `admin`.
* **Request Body:** None.
* **Success Response (`204 No Content`):**
    * Returns an empty body.
* **Error Responses:**
    * `401 Unauthorized`: No/invalid JWT provided.
    * `403 Forbidden`: User is not the owner of the property or an admin.
    * `404 Not Found`: No property found with this ID.

---

## 4. Feature: Booking System

This feature allows guests to book properties and manage their reservations.

### 4.1. `POST /api/v1/properties/:propertyId/bookings`
* **Description:** Creates a new booking for a specific property.
* **Authorization:** Authenticated User (Role: `guest`).
* **Request Body (JSON):**
    ```json
    {
      "check_in_date": "2025-11-10",
      "check_out_date": "2025-11-15"
    }
    ```
* **Validation Rules:**
    * `check_in_date`: Required, valid date, must be in the future.
    * `check_out_date`: Required, valid date, must be *after* `check_in_date`.
* **Backend Logic:**
    1.  Verify user is a `guest`.
    2.  Find property by `:propertyId`.
    3.  Check `Bookings` table for any existing, confirmed bookings for this property that overlap with the requested dates.
    4.  If dates are available, calculate `total_price`.
    5.  Call the Payment System to process the payment.
    6.  If payment is successful, create a new `Bookings` record with `status: 'Confirmed'`.
* **Success Response (`201 Created`):**
    ```json
    {
      "booking_id": "b1c2d3e4-...",
      "property_id": "p1a2b3c4-...",
      "guest_id": "a1b2c3d4-...",
      "check_in_date": "2025-11-10",
      "check_out_date": "2025-11-15",
      "total_price": 750.00,
      "status": "Confirmed",
      "booked_at": "2025-10-31T15:00:00Z"
    }
    ```
* **Error Responses:**
    * `400 Bad Request`: Invalid dates (e.g., check-out before check-in).
    * `401 Unauthorized`: No/invalid JWT provided.
    * `403 Forbidden`: User's role is not `guest`.
    * `404 Not Found`: No property found with this ID.
    * `409 Conflict`: The requested dates are not available for this property.
    * `402 Payment Required`: The payment failed.

### 4.2. `GET /api/v1/bookings/my-trips`
* **Description:** Retrieves a list of all bookings made by the currently authenticated guest.
* **Authorization:** Authenticated User (Role: `guest`).
* **Request Body:** None.
* **Success Response (`200 OK`):**
    ```json
    {
      "data": [
        {
          "booking_id": "b1c2d3e4-...",
          "property_id": "p1a2b3c4-...",
          "property_title": "Cozy Downtown Apartment",
          "city": "New York",
          "check_in_date": "2025-11-10",
          "check_out_date": "2025-11-15",
          "status": "Confirmed"
        }
        // ... other bookings
      ]
    }
    ```

### 4.3. `PUT /api/v1/bookings/:bookingId/cancel`
* **Description:** Cancels a booking.
* **Authorization:** Authenticated User (must be the `guest` who made the booking or the `host` who owns the property).
* **Request Body:** None.
* **Backend Logic:**
    1.  Find booking by `:bookingId`.
    2.  Verify the authenticated user is either `guest_id` or the `host_id` of the property.
    3.  Check cancellation policy (e.g., "Cannot cancel 24h before check-in").
    4.  If policy allows, update `status` to `Cancelled`.
    5.  Trigger refund process via Payment System if applicable.
* **Success Response (`200 OK`):**
    * Returns the updated booking object with `status: "Cancelled"`.
* **Error Responses:**
    * `401 Unauthorized`: No/invalid JWT provided.
    * `403 Forbidden`: User is not authorized to cancel this booking.
    * `404 Not Found`: No booking found with this ID.
    * `409 Conflict`: Booking cannot be cancelled (e.g., policy violation, already completed).