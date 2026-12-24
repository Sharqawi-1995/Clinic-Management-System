# 🏥 Clinic Management System

A web-based system for managing a small multi-specialty clinic's patients, doctors, appointments, medical records, prescriptions and billing, to be built with **Python and Django**.

> **Status:** Analysis and design phase. Implementation has not started. The features below are planned.

The clinic is fictional, and only fictional patient data will be used in development and testing.

---

## 🗺️ Project Phases

- [x] **1. Business simulation and requirements**
- [x] **2. Use case analysis**
- [x] **3. Database design (ERD)**
- [x] **4. System design and architecture**
- [ ] **5. Implementation and testing**

---

## 👥 User Roles

| Role | Planned responsibilities |
|---|---|
| Admin | Manage users and doctors, view totals |
| Receptionist | Register patients, book, reschedule and cancel appointments, record payments |
| Doctor | View appointments and patients, write medical records and prescriptions |
| Patient | Book appointments, view visit summaries and prescriptions, view and pay bills |

---

## 🔑 Staff Accounts

Only the admin creates staff accounts. Patients are the only users who can sign up themselves.

- When a staff member leaves, their account is deactivated, never deleted.
- A replacement gets a new account and role. A doctor also gets a department and working hours.
- A departing doctor's future appointments are reassigned within the department, or cancelled and the patients informed.
- Past medical records stay under the original doctor's name.
- The system owner creates a new admin account with `createsuperuser`.

---

## ✨ Planned Features

### 🔐 Authentication and Access Control
- Account registration, login and logout
- Secure password hashing and session-based authentication
- Role-based access, with medical records restricted to authorized users
- Welcome message by email or SMS after registration
- Log in with a unique email or phone number
- Accounts for desk-registered patients are activated by a one-time link; the patient sets the password and completes their profile
- Password reset by a one-time email link, with help from reception if access is lost
- Optional phone number for recovery by SMS or WhatsApp code (sending is simulated)

### 🧑 Patient Management
- Add, view, update and delete patients
- Auto-generated patient ID
- Search by name, patient ID or phone number, with pagination

### 👨‍⚕️ Doctor Management
- Add doctors and view their profiles
- Manage doctor schedules

### 📅 Appointment Management
- Book an appointment with a doctor, date, time slot and reason for visit
- Check that the slot is available before confirming
- Reschedule or cancel an appointment (receptionists only)

### 📋 Medical Records and Prescriptions
- Record each visit in the patient's medical history
- Issue prescriptions linked to a visit
- Show patients a read-only visit summary (date, doctor, diagnosis and advice), with private notes hidden

### 💳 Billing and Payments
- Generate invoices
- Record payments
- Let patients pay bills online (simulated, no real money)

### 📊 Dashboards and Reports
- A dashboard for each role
- Export patient records to PDF and CSV

---

## 📏 Initial Business Rules

- The clinic is open Saturday to Thursday, 09:00–17:00.
- Each appointment lasts 30 minutes.
- A doctor cannot have two appointments in the same time slot.

---

## 🚶 Walk-in Patients

A patient does not need an online account or a booking to be seen. The receptionist finds or creates their patient record and books the next free slot that day.

- If no slot is free today, the receptionist offers the next available day.
- An existing record is reused, to avoid duplicates.
- Emergencies are referred to a hospital.
- A patient can get an online account later, linked to the same record after an identity check.

---

## 🛠️ Planned Technologies

- Python 3.14
- Django 5.2
- HTML5 and CSS3
- SQLite3
- Pillow
- SMTP for email

---

## 📦 Deliverables

**Analysis and design**
- Clinic profile and business scenario
- Software Requirements Specification (SRS)
- Use case documentation and diagram
- Entity Relationship Diagram (ERD)
- System architecture diagram
- System design documentation

**Implementation**
- Working system, database and source code
- Basic testing documentation

---

## 🔮 Future Enhancements

- Email appointment reminders
- Family accounts, so parents can manage their children's appointments and records
- Analytics dashboard
- Integration with a real payment gateway
- REST API with Django REST Framework
