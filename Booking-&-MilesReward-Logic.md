# Booking and MilesReward Logic

## Booking Rules
1. A client must exist before booking a flight
2. The flight must exist and have available seats
3. Seat availability is checked before confirming booking
4. A booking is rejected if no seats are available

## MilesReward Logic
- Each booking creates a MilesReward entry
- The MilesReward records:
  - Client
  - Flight
  - Date of flight

## Discount Rule
- If a client completes **3 flights within the same civil year**:
  - A random discount code is generated
  - The discount is associated with the client
