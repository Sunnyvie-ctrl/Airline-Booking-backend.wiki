# Testing Scenarios

Base URL: `http://localhost:8085/api/v1`

---

## Scenario 1: Create User
1. **Action:** `POST /users` → Create a new user  
2. **Verify:**  
   - User appears in `GET /users`  
   - User details match the input JSON

---

## Scenario 2: Create Client
1. **Action:** Create a user (if not already existing)  
2. **Action:** `POST /clients` → Create a client linked to the user  
3. **Verify:**  
   - Client appears in `GET /clients`  
   - Linked user ID matches the client

---

## Scenario 3: Create Flight
1. **Action:** Create necessary resources:  
   - Plane (`POST /planes`)  
   - Airports (`POST /airports`)  
2. **Action:** `POST /flights` → Create a flight using the plane and airports  
3. **Verify:**  
   - Flight appears in `GET /flights`  
   - Flight details match the input

---

## Scenario 4: Search Flight
1. **Action:** `GET /flights/search?departureCity={city}&arrivalCity={city}&date={YYYY-MM-DD}`  
2. **Verify:**  
   - Response contains all flights matching the search criteria  
   - Each flight includes flight number, departure/arrival cities, times, and available seats

---

## Scenario 5: Book Flight
1. **Action:** `POST /bookings/book` → Book a flight with available seats  
2. **Verify:**  
   - Booking appears in `GET /bookings/{id}`  
   - `MilesReward` entry is created for the client  
   - Available seats decrease accordingly

---

## Scenario 6: Discount Generation
1. **Action:** Book **3 flights for the same client within the same civil year**  
2. **Verify:**  
   - A discount code is generated for the client after the 3rd flight  
   - Discount code is stored and linked to the client

