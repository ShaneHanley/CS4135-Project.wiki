Scenario 1: Doctor Sends Prescription

Dr. Smith logs into the system.

He selects a pharmacy from the available pharmacy list.

He enters patient details:

Name: John Doe

Email: johndoe@email.com

Phone: 123-456-7890

He enters medication details:

Amoxicillin 500mg

3 times daily for 7 days

He submits the prescription.

The system stores the prescription in the database.

The selected pharmacy receives the prescription instantly in their dashboard.

The prescription status is marked as "New".

Scenario 2: Pharmacy Processes Prescription

The pharmacy logs into their dashboard.

They view the new incoming prescription from Dr. Smith.

They review medication availability.

The pharmacy updates the status to:

"Processing"

The system sends an automatic email to the patient:

"Your prescription is being processed."

Once ready:

Status updated to "Ready for Pickup"

The system sends another email:

"Your prescription is ready for pickup at XYZ Pharmacy."

Scenario 3: Prescription Rejection

Pharmacy finds medication unavailable.

Pharmacy updates status to "Rejected".

System automatically emails the patient explaining:

Prescription rejected

Reason (optional note)

3. Technical Architecture Overview
Frontend

React.js

Axios for API communication

React Router for navigation

Form validation (Formik or basic validation)

JWT token stored securely (e.g., HttpOnly cookies or local storage)

Backend

Spring Boot

Spring Security with JWT

RESTful APIs

JPA/Hibernate

MySQL or PostgreSQL database

Java Mail Sender for email notifications

4. Database Entities (Basic)
User

id

username

password

role (DOCTOR / PHARMACY / ADMIN)

Pharmacy

id

name

email

address

Prescription

id

doctor_id

pharmacy_id

patient_name

patient_email

patient_phone

medication_details

status

created_at

updated_at