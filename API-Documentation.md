# API Documentation

All endpoints follow REST principles and exchange data in JSON format.

## User Endpoints
- GET /users
- GET /users/{id}
- POST /users
- PUT /users/{id}
- DELETE /users/{id}

## Client Endpoints
- GET /clients
- POST /clients
- DELETE /clients/{passportNumber}

## Employee Endpoints
- GET /employees
- POST /employees
- DELETE /employees/{id}

## Flight Endpoints
- GET /flights
- POST /flights
- PUT /flights/{flightNumber}
- DELETE /flights/{flightNumber}

## Flight Search
- GET /flights/search?departureCity=&arrivalCity=&date=

## Booking Endpoints
- POST /bookings
- GET /bookings/client/{passportNumber}
