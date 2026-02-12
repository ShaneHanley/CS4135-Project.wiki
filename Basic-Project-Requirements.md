# Electronic Prescription Management System

## Functional & Non-Functional Requirements

---

# 1. Functional Requirements

## 1.1 User Authentication & Authorization

* Doctors and pharmacies must be able to securely **log in** and **log out**.
* The system must support **Role-Based Access Control (RBAC)**:

  * Doctor role
  * Pharmacy role
* Only authorized users can access their respective dashboards.

---

# 2. Doctor Module

## 2.1 Dashboard

Doctors can view:

* Previously sent prescriptions
* Prescription status:

  * Pending
  * Approved
  * Rejected
  * Ready for Pickup
  * Other relevant status updates

## 2.2 Sending Prescription

Doctors must be able to:

* Select a pharmacy from a list of registered pharmacies
* Enter patient details:

  * Patient name
  * Contact number
  * Email address
* Attach a digital prescription file

## 2.3 Prescription Tracking

* Doctors can track prescription status updates:

  * In real-time, or
  * Via manual refresh

---

# 3. Pharmacy Module

## 3.1 Dashboard

Pharmacies can:

* View incoming prescriptions
* Filter prescriptions by status:

  * New
  * Processing
  * Completed
  * Rejected

## 3.2 Prescription Processing

Pharmacies can:

* View full prescription details
* Update prescription status:

  * Received
  * Processing
  * Ready for Pickup
  * Completed
  * Rejected

## 3.3 Email Notifications

When prescription status changes:

* The system automatically sends email notifications to the patient.

Emails must include:

* Prescription reference ID
* Updated status
* Pharmacy contact information

---

# 4. Notification System

Email notifications are triggered when:

* Prescription is received by pharmacy
* Prescription is ready for pickup
* Prescription is rejected or completed

System must support SMTP integration:

* Gmail SMTP
* SendGrid
* Other email providers

---

# 5. System Administration (Optional / Future Enhancement)

Admin capabilities:

* Manage doctors and pharmacies
* Activate or deactivate accounts
* View system logs

---

# 6. Non-Functional Requirements

## 6.1 Security

* Passwords must be encrypted (e.g., BCrypt)
* JWT-based authentication for API access
* HTTPS communication required
* Input validation to prevent:

  * SQL injection
  * Cross-site scripting (XSS)

## 6.2 Performance

* Support multiple concurrent users
* API response time under **2 seconds** under normal load

## 6.3 Reliability

* Data stored securely in a relational database:

  * MySQL or PostgreSQL
* Backup and recovery mechanisms must be considered

## 6.4 Usability

* Responsive UI built with React
* Clear and simple dashboards for:

  * Doctors
  * Pharmacies

## 6.5 Scalability

Backend must follow layered architecture:

* Controller layer
* Service layer
* Repository layer

System must be designed for future integration with:

* Payment systems
* Inventory management
* SMS notifications
