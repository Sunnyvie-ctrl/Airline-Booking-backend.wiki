# Application Architecture

The KORNN Airline backend follows a **layered architecture** to ensure maintainability and separation of concerns.

## Layers Overview

### Controller Layer
- Handles HTTP requests and responses
- Exposes REST API endpoints
- Uses DTOs for data transfer

### Service Layer
- Contains business logic
- Handles booking rules and MilesReward logic
- Acts as an intermediary between controllers and repositories

### Repository Layer
- Uses Spring Data JPA
- Handles database operations (CRUD)

### Model Layer
- Contains JPA entities
- Represents database tables

### DTO Layer
- Used to transfer data between layers
- Prevents exposing entities directly

## Architecture Diagram (Logical)

Client → Controller → Service → Repository → Database
