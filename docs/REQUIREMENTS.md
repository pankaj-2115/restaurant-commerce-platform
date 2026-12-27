# Software Requirements Specification (SRS)

## 1. Introduction

### 1.1 Purpose
The purpose of this document is to define the functional and non-functional requirements of the Restaurant Commerce Platform.

### 1.2 Project Scope
The platform will initially serve Pramod Chole Kulche Wala and will be designed to support multiple restaurants in the future.

### 1.3 Target Users
- Customers
- Restaurant Owners
- Restaurant Managers
- Restaurant Staff
- Platform Super Admin

## 2. Functional Requirements

Functional requirements describe what the system must do.

### FR-01: Restaurant Management
- The platform shall support multiple restaurants.
- Each restaurant shall have its own menu, orders, customers and settings.
- Restaurant owners shall manage their restaurant information.

### FR-02: User and Role Management
- The platform shall support role-based access control.
- Supported roles shall include Super Admin, Owner, Manager and Staff.
- Users shall only access resources permitted by their roles.

### FR-03: Menu Management
- Administrators shall create, update and delete food categories.
- Administrators shall add, edit and remove food products.
- Administrators shall update product prices and availability.
- Out-of-stock products shall not be orderable.

### FR-04: Customer Management
- Customers shall browse the menu without registration.
- Customers shall place orders using guest checkout.
- Customers shall provide their name, mobile number and delivery address.

### FR-05: Order Management
- Customers shall add products to a cart and place orders.
- Every order shall require manual restaurant acceptance.
- Administrators shall accept or reject orders.
- Administrators shall update order preparation and delivery statuses.

### FR-06: Payment Management
- The system shall display the restaurant's fixed UPI QR code.
- Customers shall submit their UTR or transaction reference.
- Administrators shall manually verify UPI payments.
- The system shall support Cash on Delivery.
- Payment status shall be maintained separately from order status.

### FR-07: Delivery Management
- Customers shall choose between restaurant-arranged and customer-arranged delivery.
- Restaurant-arranged delivery charges shall be added to the final bill.
- Customer-arranged delivery charges shall be paid separately by the customer.
- Restaurants shall configure their delivery zones.

### FR-08: Party Booking
- Customers shall submit birthday and party booking enquiries.
- Customers shall provide the event date, guest count and requirements.
- Administrators shall review and follow up on enquiries.

## 3. Non-Functional Requirements

To be documented.

## 4. Security Requirements

To be documented.

## 5. Future Enhancements

- Android and iOS applications.
- Customer loyalty and rewards.
- Coupons and promotional offers.
- Multi-restaurant onboarding and expansion.

## 6. Document Status

Draft — Requirements are subject to review and refinement.