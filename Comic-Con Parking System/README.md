# 🚗 Comic-Con Parking System — ER Diagram

## Overview

This project models a database for a **multi-zone parking system** designed for a large-scale event like Comic-Con India, where thousands of vehicles enter and exit across multiple days.

The system manages:

- Different types of vehicles (cars, bikes, EVs, etc.)
- Structured parking areas divided into zones and levels  
- Reserved parking for VIPs, exhibitors, staff, and EV charging  
- Entry and exit tracking through parking sessions  
- Ticket generation for each parking entry  
- Payment handling for parking usage  
- Real-time parking availability tracking  

This is a **scalable and real-world parking management system**, not just a simple entry-exit tracker.

---

## Goals

- Design a **clean and normalized database schema**
- Handle **real-world parking complexity**
- Support **multi-entry vehicles and reusable parking spots**
- Ensure **scalability and clarity in relationships**

---

##  Tools Used

- Eraser.io  
- Relational Database Design Approach  

---

## Entities

### Vehicles

Stores all vehicles entering the parking facility.

**Attributes:**

- vehicle_id (PK)  
- license_plate  
- owner_name  
- vehicle_category_id (FK)  
- access_category_id (FK)  

---

### VehicleCategory

Defines types of vehicles.

**Attributes:**

- vehicle_category_id (PK)  
- category_name *(Bike, Car, SUV, EV, Cab)*  

---

### AccessCategory

Represents special access privileges.

**Attributes:**

- access_category_id (PK)  
- category_name *(General, VIP, Exhibitor, Cosplayer, Staff)*  

---

### ParkingZone

Represents major parking divisions inside the venue.

**Attributes:**

- zone_id (PK)  
- zone_name  

---

### ParkingLevel

Defines levels within each parking zone.

**Attributes:**

- level_id (PK)  
- level_number  
- zone_id (FK)  

---

### ParkingSpot

Represents individual parking spots.

**Attributes:**

- spot_id (PK)  
- spot_number  
- level_id (FK)  
- spot_category_id (FK)  
- is_available  

---

### SpotCategory

Defines reservation type for parking spots.

**Attributes:**

- spot_category_id (PK)  
- category_name *(General, VIP, Staff, Exhibitor, EV Charging)*  

---

### ParkingSession

Tracks each entry and exit of a vehicle.

**Attributes:**

- session_id (PK)  
- vehicle_id (FK)  
- spot_id (FK)  
- entry_time  
- exit_time  
- status *(Active, Completed)*  

---

### ParkingTicket

Represents ticket issued at entry.

**Attributes:**

- ticket_id (PK)  
- session_id (FK)  
- issue_time  

---

### Payment

Stores payment details for each parking session.

**Attributes:**

- payment_id (PK)  
- session_id (FK)  
- amount  
- payment_time  
- payment_status *(Paid, Pending)*  
- payment_method *(UPI, Card, Cash)*  

---

## Relationships

- VehicleCategory → Vehicles (1:N)  
- AccessCategory → Vehicles (1:N)  

- ParkingZone → ParkingLevel (1:N)  
- ParkingLevel → ParkingSpot (1:N)  
- SpotCategory → ParkingSpot (1:N)  

- Vehicle → ParkingSession (1:N)  
- ParkingSpot → ParkingSession (1:N)  

- ParkingSession → ParkingTicket (1:1)  
- ParkingSession → Payment (1:1)  

---

## Design Decisions

### Why ParkingSession is central?

Instead of storing entry/exit in Vehicle or Ticket, we created a separate **ParkingSession** entity.

This allows:

- One vehicle → multiple visits  
- Tracking entry and exit independently  
- Clean separation of parking history  

---

### Why ParkingSpot is reusable?

A parking spot is not tied to a single vehicle.

- One spot → many sessions over time  
- Ensures efficient utilization of parking space  

---

### Why AccessCategory is separate?

Not all vehicles are treated equally.

This helps model:

- VIP parking  
- Exhibitor access  
- Cosplayers with props  
- Staff vehicles  

---

### Why SpotCategory exists?

Parking spots themselves have restrictions.

This allows:

- EV charging spots  
- Reserved VIP spots  
- Staff-only areas  

---

### Why Payment is separate from Session?

Separating payment allows:

- Tracking unpaid sessions  
- Supporting multiple payment methods  
- Flexibility for future extensions  

---

### Why Zone → Level → Spot hierarchy?

To model real-world parking structure:

- Zones → Large divisions  
- Levels → Floors inside zones  
- Spots → Individual parking units  

---

## Supported Use Cases

This schema supports:

- Tracking all vehicles entering the venue  
- Identifying vehicle type and access category  
- Assigning appropriate parking spots  
- Managing reserved parking areas  
- Tracking entry and exit timestamps  
- Generating parking tickets  
- Handling multiple visits by the same vehicle  
- Reusing parking spots efficiently  
- Monitoring parking availability  
- Calculating and recording parking charges  
- Tracking active (currently parked) vehicles  
- Managing payments and their status  

---

## Submission Notes

- All entities are properly normalized  
- Primary keys and foreign keys are clearly defined  
- Relationships follow real-world logic  
- Design avoids redundancy  
- Diagram is structured for readability  
- Supports scalability for large events  

---

This design reflects a **practical, real-world parking system** with proper handling of sessions, reservations, and payments.