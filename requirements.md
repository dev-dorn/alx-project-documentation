# Airbnb Clone Backend - Requirements Specifications

This document provides detailed technical and functional requirements for three key backend features: User Authentication, Property Management, and Booking System.

---

## 1. User Authentication

**Description:** Handles user registration, login, and secure authentication.

### API Endpoints

| Method | Endpoint           | Description                      |
|--------|------------------|----------------------------------|
| POST   | /api/auth/register | Register a new user              |
| POST   | /api/auth/login    | Login existing user              |
| POST   | /api/auth/logout   | Logout user and invalidate token |

### Request & Response Example

**Register User (POST /api/auth/register)**

**Request Body:**

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "StrongP@ss123",
  "role": "guest"
}
