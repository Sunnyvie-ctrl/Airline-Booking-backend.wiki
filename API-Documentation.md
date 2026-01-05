# API Documentation

All endpoints follow REST principles and exchange data in **JSON** format.  
Base URL: `http://localhost:8085/api/v1`

---

## User Endpoints
- `GET /users` → List all users
- `GET /users/{id}` → Get user by ID
- `POST /users` → Create a new user
- `PUT /users/{id}` → Update a user
- `DELETE /users/{id}` → Delete a user

---

## Client Endpoints
- `GET /clients` → List all clients
- `POST /clients` → Create a new client
- `DELETE /clients/{passportNumber}` → Delete a client by passport number

---

## Employee Endpoints
- `GET /employees` → List all employees
- `POST /employees` → Create a new employee
- `DELETE /employees/{id}` → Delete an employee by ID

---

## Flight Endpoints
- `GET /flights` → List all flights
- `POST /flights` → Create a new flight
- `PUT /flights/{flightNumber}` → Update a flight
- `DELETE /flights/{flightNumber}` → Delete a flight

---

## Flight Search
- `GET /flights/search?departureCity={city}&arrivalCity={city}&date={YYYY-MM-DD}`  
Search available flights by departure city, arrival city, and departure date

---

## Booking Endpoints
- `POST /bookings` → Create a new booking
- `POST /bookings/book` → Book a flight by providing passenger and flight details
- `GET /bookings/{id}` → Get a booking by ID
- `GET /bookings/available-seats/{flightNumber}` → Check available seats for a flight
- `DELETE /bookings/{id}` → Cancel a booking
