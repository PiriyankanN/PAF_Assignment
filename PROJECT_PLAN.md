# Smart Campus Operations Hub — IT3030 PAF Assignment 2026

---

## 1. Project Title

**Smart Campus Operations Hub**

A full-stack web application that centralises campus operations including facility booking, announcements, maintenance requests, event management, and student services into a single unified platform.

**Tech Stack:**
- **Backend:** Spring Boot (Java), REST API
- **Frontend:** React (JavaScript)
- **Database:** MySQL
- **Authentication:** JWT (JSON Web Tokens)

---

## 2. System Overview

The Smart Campus Operations Hub is designed to streamline day-to-day campus management tasks for students, lecturers, and administrators. Instead of managing bookings, notices, and service requests through multiple disconnected channels, all operations are unified in one web-based platform.

```
┌─────────────────────────────────────────────────────────────┐
│                      React Frontend                         │
│  (Dashboard | Bookings | Announcements | Events | Admin)    │
└───────────────────────┬─────────────────────────────────────┘
                        │ HTTP REST API
┌───────────────────────▼─────────────────────────────────────┐
│                   Spring Boot Backend                        │
│  Auth | Booking | Announcements | Events | Maintenance      │
└───────────────────────┬─────────────────────────────────────┘
                        │ JPA / JDBC
┌───────────────────────▼─────────────────────────────────────┐
│                      MySQL Database                          │
│  users | rooms | bookings | announcements | events |        │
│  maintenance_requests | resources                           │
└─────────────────────────────────────────────────────────────┘
```

**User Roles:**
| Role | Description |
|------|-------------|
| Admin | Full system access — manage users, rooms, resources |
| Lecturer | Post announcements, manage events, view bookings |
| Student | Book facilities, view announcements, submit requests |

---

## 3. Module Breakdown

The system is divided into **5 core modules**, each managed by a dedicated team member.

| # | Module | Responsibility |
|---|--------|----------------|
| 1 | User Authentication & Profile Management | Member 1 |
| 2 | Room & Facility Booking System | Member 2 |
| 3 | Announcements & Notice Board | Member 3 |
| 4 | Campus Events Management | Member 4 |
| 5 | Maintenance Request Management | Member 5 |

---

## 4. Member Allocation & API Endpoints

> **Note:** Replace `Member 1–5` with actual team member names.

---

### Member 1 — User Authentication & Profile Management

Handles user registration, login, role-based access, and profile management.

| # | Method | Endpoint | Description |
|---|--------|----------|-------------|
| 1 | POST | `/api/auth/register` | Register a new user (student/lecturer) |
| 2 | POST | `/api/auth/login` | Login and receive a JWT token |
| 3 | POST | `/api/auth/logout` | Invalidate the user session |
| 4 | GET | `/api/users/{id}` | Get user profile by ID |
| 5 | PUT | `/api/users/{id}` | Update user profile details |
| 6 | DELETE | `/api/admin/users/{id}` | Admin deletes a user account |
| 7 | GET | `/api/admin/users` | Admin lists all registered users |

**Database Tables:** `users`, `roles`

---

### Member 2 — Room & Facility Booking System

Handles room listings, booking requests, approvals, and cancellations.

| # | Method | Endpoint | Description |
|---|--------|----------|-------------|
| 1 | GET | `/api/rooms` | Get all available rooms/facilities |
| 2 | GET | `/api/rooms/{id}` | Get details of a specific room |
| 3 | POST | `/api/bookings` | Create a new booking request |
| 4 | GET | `/api/bookings/{id}` | Get details of a specific booking |
| 5 | GET | `/api/bookings/user/{userId}` | Get all bookings by a specific user |
| 6 | PUT | `/api/bookings/{id}/approve` | Admin/Lecturer approves a booking |
| 7 | PUT | `/api/bookings/{id}/cancel` | Cancel an existing booking |
| 8 | GET | `/api/rooms/{id}/availability` | Check room availability by date/time |

**Database Tables:** `rooms`, `bookings`

---

### Member 3 — Announcements & Notice Board

Handles creation, viewing, and management of campus-wide announcements.

| # | Method | Endpoint | Description |
|---|--------|----------|-------------|
| 1 | POST | `/api/announcements` | Create a new announcement |
| 2 | GET | `/api/announcements` | Get all announcements (paginated) |
| 3 | GET | `/api/announcements/{id}` | Get a specific announcement |
| 4 | PUT | `/api/announcements/{id}` | Update an existing announcement |
| 5 | DELETE | `/api/announcements/{id}` | Delete an announcement |
| 6 | GET | `/api/announcements/category/{category}` | Filter announcements by category |
| 7 | GET | `/api/announcements/search?keyword=` | Search announcements by keyword |

**Database Tables:** `announcements`, `announcement_categories`

---

### Member 4 — Campus Events Management

Handles event creation, registration, attendance tracking, and event listings.

| # | Method | Endpoint | Description |
|---|--------|----------|-------------|
| 1 | POST | `/api/events` | Create a new campus event |
| 2 | GET | `/api/events` | Get all upcoming events |
| 3 | GET | `/api/events/{id}` | Get details of a specific event |
| 4 | PUT | `/api/events/{id}` | Update event details |
| 5 | DELETE | `/api/events/{id}` | Cancel/delete an event |
| 6 | POST | `/api/events/{id}/register` | Register a user for an event |
| 7 | GET | `/api/events/{id}/attendees` | Get list of registered attendees |
| 8 | DELETE | `/api/events/{id}/register/{userId}` | Cancel a user's event registration |

**Database Tables:** `events`, `event_registrations`

---

### Member 5 — Maintenance Request Management

Handles campus maintenance requests from students/staff and their resolution tracking.

| # | Method | Endpoint | Description |
|---|--------|----------|-------------|
| 1 | POST | `/api/maintenance` | Submit a new maintenance request |
| 2 | GET | `/api/maintenance` | Get all maintenance requests (admin) |
| 3 | GET | `/api/maintenance/{id}` | Get a specific maintenance request |
| 4 | PUT | `/api/maintenance/{id}/status` | Update the status of a request |
| 5 | GET | `/api/maintenance/user/{userId}` | Get all requests submitted by a user |
| 6 | PUT | `/api/maintenance/{id}` | Update maintenance request details |
| 7 | DELETE | `/api/maintenance/{id}` | Delete a maintenance request |
| 8 | GET | `/api/maintenance/status/{status}` | Filter requests by status (e.g., PENDING, IN_PROGRESS, RESOLVED) |

**Database Tables:** `maintenance_requests`, `maintenance_status_log`

---

## 5. Functional Requirements

### FR-01: User Authentication & Profile Management
- Users shall be able to register with their name, email, password, and role (Student / Lecturer).
- Users shall be able to log in using their email and password and receive a JWT token.
- Authenticated users shall be able to view and update their own profile.
- Admin users shall be able to view, update, and delete any user account.
- The system shall enforce role-based access control (RBAC) to restrict API access based on user roles.

### FR-02: Room & Facility Booking System
- Users shall be able to view all available rooms and facilities with their details (name, capacity, location, type).
- Users shall be able to check room availability for a specific date and time range.
- Students and lecturers shall be able to submit a booking request for an available room.
- Admin or authorized lecturers shall be able to approve or reject booking requests.
- Users shall be able to cancel their own existing bookings.
- Users shall be able to view all their past and upcoming bookings.

### FR-03: Announcements & Notice Board
- Admin and lecturers shall be able to create and publish announcements with a title, content, category, and date.
- All authenticated users shall be able to view all active announcements.
- Users shall be able to search announcements by keyword.
- Users shall be able to filter announcements by category (e.g., Academic, Events, General).
- Admin and the announcement author shall be able to edit or delete their own announcements.

### FR-04: Campus Events Management
- Lecturers and admins shall be able to create campus events with a title, description, date, time, venue, and capacity.
- All authenticated users shall be able to view a list of upcoming events.
- Students and lecturers shall be able to register for an event, subject to available capacity.
- Users shall be able to cancel their event registration.
- Event organizers shall be able to view a list of registered attendees.
- Admins and event organizers shall be able to update or cancel events.

### FR-05: Maintenance Request Management
- Students and staff shall be able to submit maintenance requests with a description, location, and priority level.
- Admin and maintenance staff shall be able to view all submitted maintenance requests.
- Admin shall be able to update the status of a request (PENDING → IN_PROGRESS → RESOLVED).
- The requesting user shall be able to view the current status of their submitted requests.
- Admin shall be able to delete maintenance requests.
- Users shall be able to filter requests by status.

---

## 6. Non-Functional Requirements

### NFR-01: Performance
- The system shall load any page within 3 seconds under normal network conditions.
- REST API responses shall be returned within 2 seconds for standard queries.
- The system shall support up to 500 concurrent users without significant degradation.

### NFR-02: Security
- All passwords shall be stored using BCrypt hashing; plain-text passwords shall never be stored.
- API endpoints shall be secured using JWT-based authentication and role-based authorization.
- HTTPS shall be used in the production environment.
- Input data shall be validated and sanitized on both the frontend and backend to prevent SQL injection and XSS attacks.

### NFR-03: Usability
- The UI shall be responsive and accessible on both desktop and mobile browsers.
- The system shall provide meaningful error messages for invalid operations (e.g., booking a room that is already reserved).
- Navigation shall be intuitive with a consistent layout across all pages.

### NFR-04: Reliability & Availability
- The system shall have an uptime of at least 99% during academic hours.
- The system shall handle API errors gracefully and return appropriate HTTP status codes (200, 201, 400, 401, 403, 404, 500).

### NFR-05: Maintainability
- The codebase shall follow standard Java (Spring Boot) and JavaScript (React) coding conventions.
- Backend code shall be organized using the standard layered architecture: Controller → Service → Repository.
- Frontend code shall be organized into reusable React components.
- Database changes shall be managed using versioned SQL migration scripts.

### NFR-06: Scalability
- The backend architecture shall be stateless (JWT-based) to allow horizontal scaling if needed.
- The database shall use proper indexing on frequently queried columns.

---

## 7. Use Cases

### UC-01: User Registers an Account

| Field | Detail |
|-------|--------|
| **Actor** | Student / Lecturer |
| **Precondition** | User does not have an existing account |
| **Main Flow** | 1. User navigates to the registration page. 2. User fills in name, email, password, and role. 3. System validates the input and checks for duplicate email. 4. System saves the new user and returns a success message. |
| **Alternative Flow** | If the email is already registered, the system returns an error: "Email already in use." |
| **Postcondition** | A new user account is created and the user can log in. |

---

### UC-02: User Logs In

| Field | Detail |
|-------|--------|
| **Actor** | Student / Lecturer / Admin |
| **Precondition** | User has a registered account |
| **Main Flow** | 1. User enters email and password on the login page. 2. System validates credentials. 3. System generates and returns a JWT token. 4. User is redirected to the dashboard. |
| **Alternative Flow** | If credentials are invalid, the system returns an error: "Invalid email or password." |
| **Postcondition** | User is authenticated and can access protected features. |

---

### UC-03: Student Books a Room

| Field | Detail |
|-------|--------|
| **Actor** | Student / Lecturer |
| **Precondition** | User is logged in; the room exists and is available |
| **Main Flow** | 1. User navigates to Room Booking. 2. User selects a room and chooses a date and time. 3. System checks availability. 4. User submits the booking request. 5. System creates a booking with status PENDING. |
| **Alternative Flow** | If the room is already booked for the selected time, the system notifies the user. |
| **Postcondition** | A booking request is created with PENDING status, awaiting approval. |

---

### UC-04: Admin Approves a Booking

| Field | Detail |
|-------|--------|
| **Actor** | Admin |
| **Precondition** | A booking request exists with PENDING status |
| **Main Flow** | 1. Admin navigates to the Bookings management panel. 2. Admin views all pending booking requests. 3. Admin selects a booking and clicks "Approve". 4. System updates the booking status to APPROVED. |
| **Alternative Flow** | Admin can reject the booking; status is set to REJECTED. |
| **Postcondition** | The booking status is updated and the room is reserved for the requester. |

---

### UC-05: Lecturer Posts an Announcement

| Field | Detail |
|-------|--------|
| **Actor** | Lecturer / Admin |
| **Precondition** | User is logged in with Lecturer or Admin role |
| **Main Flow** | 1. User navigates to the Announcements section. 2. User fills in the title, content, and category. 3. User submits the announcement. 4. System saves and publishes the announcement. |
| **Alternative Flow** | If required fields are missing, the system displays a validation error. |
| **Postcondition** | The announcement is visible to all campus users. |

---

### UC-06: Student Registers for an Event

| Field | Detail |
|-------|--------|
| **Actor** | Student |
| **Precondition** | User is logged in; the event exists and has available capacity |
| **Main Flow** | 1. User browses the Events page. 2. User selects an event and views its details. 3. User clicks "Register". 4. System checks capacity and registers the user. |
| **Alternative Flow** | If the event is at full capacity, the system notifies the user: "Event is fully booked." |
| **Postcondition** | User is registered for the event. |

---

### UC-07: Student Submits a Maintenance Request

| Field | Detail |
|-------|--------|
| **Actor** | Student / Staff |
| **Precondition** | User is logged in |
| **Main Flow** | 1. User navigates to Maintenance Requests. 2. User fills in the description, location, and priority. 3. User submits the form. 4. System creates a request with status PENDING. |
| **Alternative Flow** | If the form is incomplete, the system shows validation errors. |
| **Postcondition** | A maintenance request is created and visible to Admin. |

---

### UC-08: Admin Updates Maintenance Request Status

| Field | Detail |
|-------|--------|
| **Actor** | Admin |
| **Precondition** | A maintenance request exists |
| **Main Flow** | 1. Admin navigates to the Maintenance panel. 2. Admin selects a request and updates its status (e.g., from PENDING to IN_PROGRESS). 3. System saves the updated status. |
| **Alternative Flow** | None |
| **Postcondition** | The request status is updated; the submitting user can see the new status. |

---

## 8. Project Structure

### Backend (Spring Boot)

```
src/
└── main/
    ├── java/com/smartcampus/
    │   ├── auth/
    │   │   ├── controller/AuthController.java
    │   │   ├── service/AuthService.java
    │   │   └── model/User.java
    │   ├── booking/
    │   │   ├── controller/BookingController.java
    │   │   ├── service/BookingService.java
    │   │   └── model/Booking.java
    │   ├── announcement/
    │   │   ├── controller/AnnouncementController.java
    │   │   ├── service/AnnouncementService.java
    │   │   └── model/Announcement.java
    │   ├── event/
    │   │   ├── controller/EventController.java
    │   │   ├── service/EventService.java
    │   │   └── model/Event.java
    │   └── maintenance/
    │       ├── controller/MaintenanceController.java
    │       ├── service/MaintenanceService.java
    │       └── model/MaintenanceRequest.java
    └── resources/
        ├── application.properties
        └── db/migration/
            ├── V1__create_users_table.sql
            ├── V2__create_rooms_bookings_table.sql
            ├── V3__create_announcements_table.sql
            ├── V4__create_events_table.sql
            └── V5__create_maintenance_table.sql
```

### Frontend (React)

```
src/
├── components/
│   ├── Navbar.jsx
│   ├── Footer.jsx
│   └── ProtectedRoute.jsx
├── pages/
│   ├── LoginPage.jsx
│   ├── RegisterPage.jsx
│   ├── DashboardPage.jsx
│   ├── BookingPage.jsx
│   ├── AnnouncementsPage.jsx
│   ├── EventsPage.jsx
│   └── MaintenancePage.jsx
├── services/
│   ├── authService.js
│   ├── bookingService.js
│   ├── announcementService.js
│   ├── eventService.js
│   └── maintenanceService.js
└── App.jsx
```

---

## 9. Database Schema (Summary)

| Table | Key Columns |
|-------|-------------|
| `users` | id, name, email, password_hash, role, created_at |
| `rooms` | id, name, capacity, location, type, is_available |
| `bookings` | id, user_id, room_id, start_time, end_time, status, created_at |
| `announcements` | id, author_id, title, content, category, created_at |
| `events` | id, organizer_id, title, description, venue, date_time, capacity |
| `event_registrations` | id, event_id, user_id, registered_at |
| `maintenance_requests` | id, submitted_by, description, location, priority, status, created_at |

---

*This document serves as the official project plan for IT3030 PAF Assignment 2026.*
