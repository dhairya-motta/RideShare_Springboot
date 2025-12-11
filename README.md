# 🚀 RideShare Backend

A mini Ride Sharing backend built with Spring Boot, MongoDB, and JWT Authentication.

## 📋 Features

- ✔ User Registration & Login with JWT Authentication
- ✔ BCrypt Password Encoding
- ✔ Role-based Authorization (ROLE_USER, ROLE_DRIVER)
- ✔ Request Rides (Passengers)
- ✔ View Pending Ride Requests (Drivers)
- ✔ Accept Rides (Drivers)
- ✔ Complete Rides
- ✔ View User's Own Rides
- ✔ Input Validation
- ✔ Global Exception Handling

## 🛠 Technology Stack

- Spring Boot 3.2.0
- MongoDB
- JWT (JSON Web Tokens)
- Spring Security
- Jakarta Validation
- Lombok

## 📁 Project Structure

```
src/
 ├── main/
 │    ├── java/org/example/rideshare/
 │    │     ├── model/          (User, Ride entities)
 │    │     ├── repository/     (MongoDB repositories)
 │    │     ├── service/        (Business logic)
 │    │     ├── controller/     (REST endpoints)
 │    │     ├── config/         (Security, JWT filter)
 │    │     ├── dto/            (Request/Response DTOs)
 │    │     ├── exception/      (Exception handling)
 │    │     └── util/           (JWT utility)
 │    └── resources/
 │            └── application.properties
```

## 🚦 Prerequisites

- Java 17+
- Maven
- MongoDB running on localhost:27017

## ▶️ Running the Application

1. Start MongoDB:
```bash
mongod
```

2. Run the application:
```bash
mvn spring-boot:run
```

The application will start on `http://localhost:8081`

## 📡 API Endpoints

### Authentication (Public)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login and get JWT token |

### Rides (User)

| Method | Endpoint | Description | Role |
|--------|----------|-------------|------|
| POST | `/api/v1/rides` | Create a ride request | ROLE_USER |
| GET | `/api/v1/user/rides` | Get user's own rides | ROLE_USER |

### Rides (Driver)

| Method | Endpoint | Description | Role |
|--------|----------|-------------|------|
| GET | `/api/v1/driver/rides/requests` | View pending rides | ROLE_DRIVER |
| POST | `/api/v1/driver/rides/{id}/accept` | Accept a ride | ROLE_DRIVER |

### Rides (Both)

| Method | Endpoint | Description | Role |
|--------|----------|-------------|------|
| POST | `/api/v1/rides/{id}/complete` | Complete a ride | ROLE_USER or ROLE_DRIVER |

## 🧪 Testing with cURL

### 1. Register a User
```bash
curl -X POST http://localhost:8081/api/auth/register -H "Content-Type: application/json" -d "{\"username\":\"john\",\"password\":\"1234\",\"role\":\"ROLE_USER\"}"
```

### 2. Register a Driver
```bash
curl -X POST http://localhost:8081/api/auth/register -H "Content-Type: application/json" -d "{\"username\":\"driver1\",\"password\":\"abcd\",\"role\":\"ROLE_DRIVER\"}"
```

### 3. Login
```bash
curl -X POST http://localhost:8081/api/auth/login -H "Content-Type: application/json" -d "{\"username\":\"john\",\"password\":\"1234\"}"
```

Response:
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "username": "john",
  "role": "ROLE_USER"
}
```

### 4. Create a Ride (User)
```bash
curl -X POST http://localhost:8081/api/v1/rides -H "Authorization: Bearer <token>" -H "Content-Type: application/json" -d "{\"pickupLocation\":\"Koramangala\",\"dropLocation\":\"Indiranagar\"}"
```

### 5. View Pending Rides (Driver)
```bash
curl -X GET http://localhost:8081/api/v1/driver/rides/requests -H "Authorization: Bearer <driver_token>"
```

### 6. Accept a Ride (Driver)
```bash
curl -X POST http://localhost:8081/api/v1/driver/rides/{rideId}/accept -H "Authorization: Bearer <driver_token>"
```

### 7. Complete a Ride
```bash
curl -X POST http://localhost:8081/api/v1/rides/{rideId}/complete -H "Authorization: Bearer <token>"
```

### 8. Get User's Rides
```bash
curl -X GET http://localhost:8081/api/v1/user/rides -H "Authorization: Bearer <user_token>"
```

## 🔐 JWT Authentication

All protected endpoints require a JWT token in the Authorization header:
```
Authorization: Bearer <your_jwt_token>
```

The token contains:
- username
- role
- issuedAt
- expiry (24 hours)

## 📊 Ride Status Flow

```
REQUESTED → ACCEPTED → COMPLETED
```

- **REQUESTED**: Ride created by user
- **ACCEPTED**: Driver accepted the ride
- **COMPLETED**: Ride finished

## ⚠️ Error Handling

The API returns standardized error responses:

```json
{
  "error": "VALIDATION_ERROR",
  "message": "Pickup is required",
  "timestamp": "2025-12-11T17:21:34"
}
```

Error Types:
- `VALIDATION_ERROR` - Input validation failed
- `NOT_FOUND` - Resource not found
- `BAD_REQUEST` - Invalid request
- `INTERNAL_ERROR` - Server error

## 🔒 Security Features

- BCrypt password encoding
- JWT-based authentication
- Role-based authorization
- Stateless session management
- CSRF protection disabled (for API)

## 📝 Configuration

Edit `src/main/resources/application.properties`:

```properties
server.port=8081
spring.data.mongodb.uri=mongodb://localhost:27017/rideshare
jwt.secret=mySecretKeyForJWTTokenGenerationAndValidationPurpose12345
jwt.expiration=86400000
```

## 👨‍💻 Author

Student Mini Project - RideShare Backend
