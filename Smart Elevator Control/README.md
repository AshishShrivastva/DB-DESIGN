# Smart Elevator Control System — ER Diagram

## Overview

This project models a database for an **intelligent elevator control platform** designed for large-scale infrastructures such as corporate buildings, malls, airports, hospitals, and residential complexes.

Unlike traditional standalone elevators, this system manages **multiple elevators across multiple buildings**, handling real-time ride requests, efficient elevator allocation, and operational monitoring.

The ER diagram supports:

* Multi-building infrastructure management
* Multiple elevators per building
* Floor-level request tracking
* Smart ride assignment to elevators
* Elevator status monitoring (idle, moving, maintenance)
* Ride logging for analytics and performance tracking
* Maintenance history tracking without overwriting data
* Clear separation of static and dynamic system data

This design focuses on **scalability, clarity, and real-world system behavior**.

---

## Goals

* Build a normalized and scalable database schema
* Handle real-time elevator request workflows
* Separate configuration data from dynamic operational data
* Enable performance tracking and analytics
* Ensure maintainability for large infrastructure systems

---

## 🛠 Tools Used

* Eraser.io
* Relational Database Design Principles

---

## Entities

### Building

Stores information about buildings connected to the platform.

Attributes:

* building_id (PK, int)
* name (varchar)
* location (varchar)
* type (varchar)
* total_floors (int)

---

### Floor

Represents floors within a building.

Attributes:

* floor_id (PK, int)
* building_id (FK, int)
* floor_number (int)
* zone (varchar)

Relationship:

* One building contains multiple floors

---

### ElevatorShaft

Represents physical shafts in which elevators operate.

Attributes:

* shaft_id (PK, int)
* building_id (FK, int)
* shaft_number (int)

---

### Elevator

Stores elevator configuration and static properties.

Attributes:

* elevator_id (PK, int)
* shaft_id (FK, int)
* building_id (FK, int)
* capacity (int)
* current_floor (int)
* is_active (boolean)

Important:

* This table only stores **static configuration data**
* Does not contain ride or request history

---

### ElevatorFloorMap

Maps elevators to the floors they can serve.

Attributes:

* id (PK, int)
* elevator_id (FK, int)
* floor_id (FK, int)

Used for:

* Resolving many-to-many relationship between elevators and floors

---

### FloorRequest

Represents ride requests generated from floors.

Attributes:

* request_id (PK, int)
* source_floor_id (FK, int)
* destination_floor_id (FK, int)
* request_time (datetime)
* status (varchar)

---

### RideAssignment

Represents assignment of a request to a specific elevator.

Attributes:

* assignment_id (PK, int)
* request_id (FK, int)
* elevator_id (FK, int)
* assigned_time (datetime)

Notes:

* Each request is assigned to exactly one elevator

---

### RideLog

Stores completed ride/trip history.

Attributes:

* ride_id (PK, int)
* elevator_id (FK, int)
* request_id (FK, int)
* start_floor_id (FK, int)
* end_floor_id (FK, int)
* start_time (datetime)
* end_time (datetime)
* duration (int)

Used for:

* Analytics and reporting
* Tracking elevator usage

---

### ElevatorStatus

Tracks dynamic status of elevators over time.

Attributes:

* status_id (PK, int)
* elevator_id (FK, int)
* status (varchar)
* updated_at (datetime)

Important:

* Separated from elevator entity to avoid mixing real-time data with static data

---

### Maintenance

Stores maintenance records for elevators.

Attributes:

* maintenance_id (PK, int)
* elevator_id (FK, int)
* start_date (datetime)
* end_date (datetime)
* description (varchar)
* status (varchar)

---

## Relationships

* Building → Floor (1:N)
* Building → ElevatorShaft (1:N)
* Building → Elevator (1:N)
* ElevatorShaft → Elevator (1:1)
* Elevator ↔ Floor (M:N via ElevatorFloorMap)
* Floor → FloorRequest (1:N) [source & destination]
* FloorRequest → RideAssignment (1:1)
* Elevator → RideAssignment (1:N)
* Elevator → RideLog (1:N)
* FloorRequest → RideLog (1:N)
* Elevator → ElevatorStatus (1:N)
* Elevator → Maintenance (1:N)

---

## Design Decisions

### Why ElevatorFloorMap?

An elevator can serve multiple floors, and a floor can be served by multiple elevators.

This creates a **many-to-many relationship**, which is resolved using a mapping table.

---

### Why separate RideAssignment and RideLog?

The system separates:

* Assignment (decision phase)
* Execution (actual ride)

This ensures:

* Better tracking of system decisions
* Cleaner data modeling
* Ability to analyze assignment vs execution performance

---

### Why ElevatorStatus is separate?

Elevator status changes frequently.

Separating it:

* Prevents constant updates to elevator table
* Maintains status history
* Improves system performance

---

### Why Maintenance is independent?

Maintenance should not overwrite elevator data.

This allows:

* Tracking maintenance history
* Analyzing downtime
* Ensuring operational transparency

---

### Why RideLog exists?

Instead of storing ride data in elevator:

* Keeps elevator table clean
* Supports analytics like:
  * number of rides per day
  * most used elevator
  * average ride duration

---

## Supported Use Cases

This schema supports:

* Managing multiple buildings and their infrastructure
* Tracking floors and elevator distribution
* Mapping elevators to serviceable floors
* Handling real-time ride requests
* Assigning elevators efficiently
* Tracking pending and completed requests
* Recording ride history for analytics
* Monitoring elevator status in real-time
* Tracking maintenance lifecycle
* Identifying high-usage elevators
* Performance optimization and reporting

---

## Submission Notes

* Primary keys and foreign keys are clearly defined with data types
* Relationships are normalized and logically structured
* Many-to-many relationships handled properly
* Static and dynamic data separation is maintained
* Design is scalable and production-ready
* Diagram is structured for readability and clarity

---

Built with a focus on real-world infrastructure systems and scalable backend design 🚀