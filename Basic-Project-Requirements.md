1.1 Functional Requirements
1. User Authentication & Authorization

Doctors and pharmacies must be able to securely log in and log out.

The system must support role-based access control:

Doctor role

Pharmacy role

Only authorized users can access their respective dashboards.

2. Doctor Module
2.1 Dashboard

Doctors can view:

Previously sent prescriptions

Prescription status (Pending, Approved, Rejected, Ready for Pickup, etc.)

2.2 Create Prescription

Doctor must be able to:

Select a pharmacy from a list of registered pharmacies

Enter patient details:

Patient name

Contact number

Email address

Enter prescription details:

Medication name(s)

Dosage

Instructions

Notes (optional)

Doctor submits the prescription electronically to the selected pharmacy.

2.3 Prescription Tracking

Doctors can track prescription status updates in real-time or via refresh.

3. Pharmacy Module
3.1 Dashboard

Pharmacies can:

View incoming prescriptions

Filter prescriptions by status (New, Processing, Completed, Rejected)

3.2 Prescription Processing

Pharmacy can:

View full prescription details

Update prescription status:

Received

Processing

Ready for Pickup

Completed

Rejected

3.3 Email Notifications

When prescription status changes:

The system automatically sends email notifications to the patient.

Emails should include:

Prescription reference ID

Updated status

Pharmacy contact information

4. Notification System

Email notifications triggered on:

Prescription received by pharmacy

Prescription ready for pickup

Prescription rejected or completed

System should use SMTP integration (e.g., Gmail SMTP, SendGrid, etc.)

5. System Administration (Optional / Future Enhancement)

Admin can:

Manage doctors and pharmacies

Activate/deactivate accounts

View system logs

1.2 Non-Functional Requirements
1. Security

Passwords must be encrypted (e.g., BCrypt).

JWT-based authentication for API access.

HTTPS communication.

Input validation to prevent SQL injection and XSS.

2. Performance

System should support multiple concurrent users.

API response time should be under 2 seconds under normal load.

3. Reliability

Data must be stored securely in a relational database (e.g., MySQL/PostgreSQL).

Backup and recovery mechanisms should be considered.

4. Usability

Responsive UI using React.

Clear and simple dashboard for both doctors and pharmacies.

5. Scalability

Backend should follow layered architecture:

Controller

Service

Repository

Designed for future integration with:

Payment systems

Inventory management

SMS notifications