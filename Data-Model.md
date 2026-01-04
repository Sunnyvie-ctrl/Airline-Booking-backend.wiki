# Data Model

The application uses a relational database with the following entities:

## User
- id
- firstname
- lastname
- address
- email
- phone
- birthdate

## Client
- passportNumber (PK)
- user (FK)

## Employee
- idEmp
- profession
- title
- user (FK)

## Plane
- idPlane
- brand
- model
- manufacturingYear

## Airport
- idAirport
- nameAirport
- countryAirport
- cityAirport

## Flight
- flightNumber (PK)
- departureCity
- arrivalCity
- departureHour
- arrivalHour
- departureAirport (FK)
- arrivalAirport (FK)
- plane (FK)
- numberOfSeat
- seat prices by class

## Book
- idReservation
- flight (FK)
- client (FK)
- typeOfSeat

## MilesReward
- client (FK)
- flight (FK)
- date

## Relationships Summary
- One User → One Client OR Employee
- One Flight → One Plane
- One Flight → Many Bookings
- One Client → Many MilesRewards
