# Pharmacy Management Prescription Tracking System

A full-stack pharmacy platform that manages the complete prescription lifecycle, inventory, billing, and patient engagement using a **React frontend** and **Spring Boot microservices backend**.

---

## Overview

* End-to-end digital pharmacy system
* Covers prescription intake, clinical checks, filling, pickup/delivery, billing, and reporting
* **Frontend:** React + Redux Toolkit, protected routing, robust form and error handling, production deployment
* **Backend:** Spring Boot microservices behind an API Gateway, secured with JWT and role-based access control

---

## Core Features

### Prescription Lifecycle

* Intake (e-Rx, scanned, phone)
* Validation and verification
* Filling workflow
* Pickup or delivery tracking

### Notifications

* SMS, email, and push notifications for:

  * Refill reminders
  * Pickup readiness
  * Delivery updates
  * Medication adherence reminders

---

## Non-Core Features

### Analytics & Reporting

* Sales tracking
* Prescription volume metrics
* Inventory turnover analysis
* Adherence tracking
* Controlled substance reporting

### Inventory Management

* Lot-level tracking
* FIFO depletion
* Expiry monitoring
* Auto-reorder functionality
* Refrigeration flags

### Billing

* Patient invoices
* Multi-tender payments
* Coupons and discounts
* Refund processing
* Outstanding balance tracking

---

## User Roles

### Pharmacist

* Verify and enter prescriptions
* Manage controlled substances
* Prepare and process fills
* Manage stock and inventory
* Process refill requests

### Prescriber

* Send e-prescriptions
* Approve or deny refill requests
* Track prescription status

### Patient

* Request refills
* View prescription history
* Choose pickup or delivery

### System Administrator

* Manage users and permissions
* Configure system settings
* View audit logs
---

## System Architecture

### Frontend (React)

* Functional components with React hooks (useEffect, useRef, etc.)
* Redux Toolkit for global state management
* Client-side routing with dynamic and role-protected routes (patient, pharmacist, manager)
* API integration with pending / fulfilled / rejected states
* Axios interceptors for 401 responses and token expiry handling
* Shared layout (navbar, footer, sidebars)
* Strict form validation
* Reusable components and utility modules
* Environment-driven configuration via `.env`
* Secure token handling
* Linted and production-deployed build

---

### Backend (Spring Boot Microservices)

#### Microservices

* User Service
* Prescription Service
* Patient Service
* Inventory Service
* Billing Service
* Order Fulfillment Service
* Notification Service
* Analytics Service
* API Gateway

#### Architecture Design

* Layered architecture:

  * Controller layer
  * Service layer
  * Repository layer
* DTOs across service boundaries
* Bean Validation for request validation

#### Security & Gateway

* Spring Cloud Gateway as single entry point
* JWT-based stateless authentication
* Role-based access control (RBAC) via annotations
* CORS configuration

#### Communication

* REST for synchronous communication
* RabbitMQ event messaging for asynchronous processes:

  * Prescriptions
  * Inventory updates
  * Claims processing
  * Payments
  * Notifications

#### Persistence

* Spring Data JPA
* Relational database (PostgreSQL / H2)
* Complex entity relationships
* Audit trail support

#### Reliability & Observability

* Global exception handling
* Standardised error responses
* OpenAPI / Swagger live API documentation

---

## Frontend Routes & State Management

### Patient Routes

* Dashboard
* Prescriptions
* Refill requests
* Medication history
* Profile
* Payments
* Delivery scheduling

### Pharmacist Routes

* Dashboard
* Pending verifications
* Fill queue
* Drug information
* Fill workflow
* Inventory management
* Shipment receiving
* Refill processing

### Manager Routes

* High-level metrics dashboard
* Reports and analytics
* Financial overview

### Global State (Redux Slices)

* Authentication
* Prescriptions
* Drugs
* Patients
* Inventory
* Billing
* Orders
* Notifications
* Analytics

---
