# 🏥 Clinic Appointment and Diagnostics Platform — ER Diagram

## Overview

This project models a database for a **modern clinic management system** that handles appointments, consultations, diagnostic tests, reports, and payments.

The system is designed for a **clinic-level setup**, not a full-scale hospital, focusing on simplicity, clarity, and real-world usability.

It supports:

* Patients booking appointments with doctors  
* Doctors conducting consultations (visits)  
* Prescribing diagnostic tests during consultations  
* Generating reports after tests are completed  
* Tracking payments for appointments or consultations  

---

## 🚀 Goals

* Build a clean and practical ER design  
* Understand real-world clinic workflows  
* Maintain proper normalization and relationships  
* Keep the system scalable but not overly complex  


---

## 🛠 Tools Used

* Eraser.io  
* Relational database design approach  

---

## 🧩 Entities

### Patients

Stores patient information.

**Attributes:**

* patient_id (PK)  
* name  
* age  
* gender  
* phone  
* email  
* address  
* created_at  

---

### Doctors

Stores doctor details.

**Attributes:**

* doctor_id (PK)  
* name  
* phone  
* email  
* experience_years  
* specialty_id (FK)  

---

### Specialties

Defines doctor specializations.

**Attributes:**

* specialty_id (PK)  
* name  
* description  

**Relationship:**

* One specialty can have multiple doctors  

---

### Appointments

Represents booking made by a patient with a doctor.

**Attributes:**

* appointment_id (PK)  
* patient_id (FK)  
* doctor_id (FK)  
* appointment_date  
* appointment_time  
* status (booked, cancelled, completed, no-show)  
* created_at  

---

### Consultations

Represents the **actual visit** of a patient with a doctor.

**Attributes:**

* consultation_id (PK)  
* appointment_id (FK)  
* patient_id (FK)  
* doctor_id (FK)  
* consultation_date  
* diagnosis  
* notes  

**Key Insight:**

* Not every appointment results in a consultation  
* This separation reflects real-world scenarios  

---

### Diagnostic_Tests

Stores the list of available diagnostic tests.

**Attributes:**

* test_id (PK)  
* test_name  
* description  
* cost  

---

### Test_Orders

Represents tests prescribed during a consultation.

**Attributes:**

* test_order_id (PK)  
* consultation_id (FK)  
* test_id (FK)  
* status (prescribed, in-progress, completed)  

**Key Insight:**

* One consultation can have multiple test orders  

---

### Reports

Stores results of diagnostic tests.

**Attributes:**

* report_id (PK)  
* test_order_id (FK)  
* report_details  
* report_date  
* remarks  

**Relationship:**

* One test order generates one report  

---

### Payments

Handles all financial transactions.

**Attributes:**

* payment_id (PK)  
* patient_id (FK)  
* appointment_id (FK, optional)  
* consultation_id (FK, optional)  
* amount  
* payment_method  
* payment_status  
* payment_date  

**Key Insight:**

* Payments can be linked to either:
  * Appointment  
  * Consultation  

---

## 🔗 Relationships

* Patient → Appointments (1:N)  
* Doctor → Appointments (1:N)  
* Appointment → Consultation (1:0..1)  
* Patient → Consultations (1:N)  
* Doctor → Consultations (1:N)  
* Consultation → Test_Orders (1:N)  
* Diagnostic_Test → Test_Orders (1:N)  
* Test_Order → Report (1:1)  
* Patient → Payments (1:N)  
* Appointment → Payments (1:N, optional)  
* Consultation → Payments (1:N, optional)  
* Specialty → Doctors (1:N)  

---

## 🧠 Design Decisions

### Why separate Appointment and Consultation?

An appointment is just a booking, while a consultation represents the **actual visit**.

This allows:

* Tracking no-shows or cancellations  
* Handling cases where patients don’t show up  
* Keeping the system realistic  

---

### Why are tests linked to Consultation?

Tests are prescribed **only after a doctor evaluates the patient**, not at booking time.

So:

* Consultation → Test Orders (correct flow)  

---

### Why use Test_Orders instead of directly linking tests?

Because:

* A consultation can have multiple tests  
* Each test has its own status  

This avoids redundancy and improves tracking.

---

### Why is Report linked to Test_Order?

Each prescribed test produces **one report**.

This ensures:

* Clear one-to-one mapping  
* Easy tracking of test results  

---

### Why flexible Payment structure?

Payments in clinics can vary:

* Consultation fees  
* Appointment booking charges  
* Test payments  

So we allow:

* Payment → Appointment (optional)  
* Payment → Consultation (optional)  

---

### Why Specialty as a separate entity?

Instead of storing specialty as text:

* It avoids duplication  
* Allows structured filtering  
* Supports future expansion  

---

## 💡 Supported Use Cases

This schema supports:

* Patients booking multiple appointments  
* Doctors handling multiple patients  
* Tracking appointment status (cancelled, completed, etc.)  
* Recording actual consultations  
* Prescribing multiple diagnostic tests  
* Generating reports for each test  
* Tracking complete patient visit history  
* Handling payments flexibly  
* Managing doctor specialties  

---

## ✅ Submission Notes

* Primary keys and foreign keys are clearly defined  
* Relationships are normalized and structured  
* Real-world logic is preserved  
* No unnecessary redundancy  
* Design is clean, scalable, and readable  
* Diagram layout is organized for clarity  

---

## 🚀 Final Note

This design focuses on **simplicity with correctness**.

It avoids over-engineering while still supporting:
* real clinic workflows  
* proper data tracking  
* future scalability  