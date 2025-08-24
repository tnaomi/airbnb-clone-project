# airbnb-clone-project


## 🚀 Objective

- The backend for the Airbnb Clone project is designed to provide a robust and scalable foundation for managing user interactions, property listings, bookings, and payments. This backend will support various functionalities required to mimic the core features of Airbnb, ensuring a smooth experience for users and hosts.

## 🏆 Project Goals

1. **User Management**: Implement a secure system for user registration, authentication, and profile management.</li>
2. **Property Management**: Develop features for property listing creation, updates, and retrieval.
3. **Booking System**: Create a booking mechanism for users to reserve properties and manage booking details.
4. **Payment Processing**: Integrate a payment system to handle transactions and record payment details.
5. **Review System**: Allow users to leave reviews and ratings for properties.
6. **Data Optimization**: Ensure efficient data retrieval and storage through database optimizations.

## 🛠️ Features Breakdown

### 1. API Documentation

**OpenAPI Standard**: The backend APIs are documented using the OpenAPI standard to ensure clarity and ease of integration.

**Django REST Framework**: Provides a comprehensive RESTful API for handling CRUD operations on user and property data.

**GraphQL**: Offers a flexible and efficient query mechanism for interacting with the backend.

### 2. User Authentication

**Endpoints**: ``/users/``, ``/users/{user_id}/``

**Features**: Register new users, authenticate, and manage user profiles.

### 3. Property Management

**Endpoints**: ``/properties/``, ``/properties/{property_id}/``

**Features**: Create, update, retrieve, and delete property listings.

### 4. Booking System

**Endpoints** : ``/bookings/``, ``/bookings/{booking_id}/``

**Features**: Make, update, and manage bookings, including check-in and check-out details.

### 5. Payment Processing

**Endpoints**: ``/payments/``

**Features**: Handle payment transactions related to bookings.

### 6. Review System

**Endpoints**: ``/reviews/``, ``/reviews/{review_id}/``

**Features**: Post and manage reviews for properties.

### 7. Database Optimizations

**Indexing**: Implement indexes for fast retrieval of frequently accessed data.

**Caching**: Use caching strategies to reduce database load and improve performance.

## ⚙️ Technology Stack

1. **Django**: A high-level Python web framework used for building the RESTful API.
2. **Django REST Framework**: Provides tools for creating and managing RESTful APIs.
3. **PostgreSQL**: A powerful relational database used for data storage.
4. **GraphQL**: Allows for flexible and efficient querying of data.
5. **Celery**: For handling asynchronous tasks such as sending notifications or processing payments.
6. **Redis**: Used for caching and session management.
7. **Docker**: Containerization tool for consistent development and deployment environments.
8. **CI/CD Pipelines**: Automated pipelines for testing and deploying code changes.

## 👥 Team Roles

1. **Backend Developer**: Responsible for implementing API endpoints, database schemas, and business logic.
2. **Database Administrator**: Manages database design, indexing, and optimizations.
3. **DevOps Engineer**: Handles deployment, monitoring, and scaling of the backend services.
4. **QA Engineer**: Ensures the backend functionalities are thoroughly tested and meet quality standards.

## Database Design

### 1. Users

This defines the authenticated user accessing system and is used to also set permissions.

- `user_id`: `Primary Key`, `UUID`, `max length 36`
- `first_name`: First name of the user, `string`, `not nullable`, `max length 50`
- `last_name`: User's last name, `string`, `not nullable`, `max length 50`
- `middle_name`: User's middle name, `string`, `optional`
- `date_of_birth`: User's date of birth, can be used to personalise listings, `date string`, `not nullable`
- `created_by`: User who created this record, `UUID`, `not nullable`, `not editable`
- `created_at`: Date of record creation, `date string`, `not nullable`, `auto now`, `not editable`
- `updated_by`: User who updated this record, `UUID`, `nullable`, `editable`
- `updated_at`: Date of record update, `date string`, `nullable`, `auto now`, `editable`
- `deleted_by`: User who deleted this record, `UUID`, `nullable`, `editable`
- `deleted_at`: Date of record archival, `date string`, `nullable`, `auto now`, `editable`

Relation

`attribute`: One to Many, on `attribute_id`

### 2. Address

Polymorphic table storing addresses, scalable

- `address_id`: `Primary Key`, `UUID`, `max length 36`
- `entity_id`: `UUID`, `max length 36`
- `entity_type`: Entity type associated with the address eg `User`, `Property`
- `address_type`: Address type eg `Postal`, `Billing`, `Residential`
- `address_line_1`: First address line, `string`, `not nullable`
- `address_line_2`: Second address line, `string`, `nullable`
- `city`: City name, `string`, `not nullable`, `max length 50`
- `country`: Country name, `string`, `not nullable`, `max length 50`
- `postal code`: Postal code, `string`, `not nullable`, `max length 10`
- `created_by`: User who created this record, `UUID`, `not nullable`, `not editable`
- `created_at`: Date of record creation, `date string`, `not nullable`, `auto now`, `not editable`
- `updated_by`: User who updated this record, `UUID`, `nullable`, `editable`
- `updated_at`: Date of record update, `date string`, `nullable`, `auto now`, `editable`
- `deleted_by`: User who deleted this record, `UUID`, `nullable`, `editable`
- `deleted_at`: Date of record archival, `date string`, `nullable`, `auto now`, `editable`

### 3. Property

Defines the property listing

- `property_id`: `Primary Key`, `UUID`, `max length 36`
- `property_name`: Property name, `string`, `max length 50`, `not nullable`
- `property_description`: Property description, `text`, `not nullable`
- `year_built`: Date property was built, `year/date string`, `not nullable`, `max length 6`
- `listing_price`: Price for property listing, `number`, `not nullable`
- `created_by`: User who created this record, `UUID`, `not nullable`, `not editable`
- `created_at`: Date of record creation, `date string`, `not nullable`, `auto now`, `not editable`
- `updated_by`: User who updated this record, `UUID`, `nullable`, `editable`
- `updated_at`: Date of record update, `date string`, `nullable`, `auto now`, `editable`
- `deleted_by`: User who deleted this record, `UUID`, `nullable`, `editable`
- `deleted_at`: Date of record archival, `date string`, `nullable`, `auto now`, `editable`

### 4. Amenity

Defines an amenity that is near a property

- `amenity_id`: `Primary Key`, `UUID`, `max length 36`
- `amenity_name`: Name of amenity, `string`, `max length 50`, `not nullable`
- `amenity_description`: Description of the amenity, `text`, `not nullable`
- `created_by`: User who created this record, `UUID`, `not nullable`, `not editable`
- `created_at`: Date of record creation, `date string`, `not nullable`, `auto now`, `not editable`
- `updated_by`: User who updated this record, `UUID`, `nullable`, `editable`
- `updated_at`: Date of record update, `date string`, `nullable`, `auto now`, `editable`
- `deleted_by`: User who deleted this record, `UUID`, `nullable`, `editable`
- `deleted_at`: Date of record archival, `date string`, `nullable`, `auto now`, `editable`


### 5. Attribute

Stores property attributes

- `attribute_id`: `Primary Key`, `UUID`, `max length 36`
- `attribute_name`: Name of attribute, `string`, `max length 50`, `not nullable`
- `attribute_type`: Type of attribute eg `number`, `string`, `string`, `max length 50`, `not nullable`
- `attribute_description`: Description of attribute, `text`, `not nullable`
- `created_by`: User who created this record, `UUID`, `not nullable`, `not editable`
- `created_at`: Date of record creation, `date string`, `not nullable`, `auto now`, `not editable`
- `updated_by`: User who updated this record, `UUID`, `nullable`, `editable`
- `updated_at`: Date of record update, `date string`, `nullable`, `auto now`, `editable`
- `deleted_by`: User who deleted this record, `UUID`, `nullable`, `editable`
- `deleted_at`: Date of record archival, `date string`, `nullable`, `auto now`, `editable`

### 6. Booking

Defines a property booking

- `booking_id`: `Primary Key`, `UUID`, `max length 36`
- `property_id`: `FK`, `UUID`, `max length 36`
- `user_id`: User making the booking, `FK`, `User`
- `date_of_entry`: Booked start time, `date string`, `not nullable`
- `date_of_exit`: Booked exit time, `date string`, `not nullable`
- `created_by`: User who created this record, `UUID`, `not nullable`, `not editable`
- `created_at`: Date of record creation, `date string`, `not nullable`, `auto now`, `not editable`
- `updated_by`: User who updated this record, `UUID`, `nullable`, `editable`
- `updated_at`: Date of record update, `date string`, `nullable`, `auto now`, `editable`
- `deleted_by`: User who deleted this record, `UUID`, `nullable`, `editable`
- `deleted_at`: Date of record archival, `date string`, `nullable`, `auto now`, `editable`

Relation:

- `User` on `user_id`
- `Property` on `property_id`

### 7. Review

Defines a property review

- `review_id`: `Primary Key`, `UUID`, `max length 36`
- `booking_id`: `FK`, `UUID`, `max length 36`, `nullable`
- `user_id`: `FK`, `User`
- `property_id`: `FK`, `Property`
- `review_title`: `string`, `max length 50`, `not nullable`
- `review_stars`: `number`, `max 5`, `not nullable`, `default: 1`
- `review_body`: `text`, `not nullable`
- `created_by`: User who created this record, `UUID`, `not nullable`, `not editable`
- `created_at`: Date of record creation, `date string`, `not nullable`, `auto now`, `not editable`
- `updated_by`: User who updated this record, `UUID`, `nullable`, `editable`
- `updated_at`: Date of record update, `date string`, `nullable`, `auto now`, `editable`
- `deleted_by`: User who deleted this record, `UUID`, `nullable`, `editable`
- `deleted_at`: Date of record archival, `date string`, `nullable`, `auto now`, `editable`

Relation

- `User` on `user_id`
- `Booking` on `booking_id`
- `Property` on `property_id`

### 8. Payment

Defines a payment

- `payment_id`: `Primary Key`, `UUID`, `max length 36`
- `booking_id`: `FK`, `Booking`
- `payment_number`: `string`, `max length 20`
- `payment_method`: `string`
- `payment_reference`: `string`
- `payment_reference_number`: `string`
- `created_by`: User who created this record, `UUID`, `not nullable`, `not editable`
- `created_at`: Date of record creation, `date string`, `not nullable`, `auto now`, `not editable`
- `updated_by`: User who updated this record, `UUID`, `nullable`, `editable`
- `updated_at`: Date of record update, `date string`, `nullable`, `auto now`, `editable`
- `deleted_by`: User who deleted this record, `UUID`, `nullable`, `editable`
- `deleted_at`: Date of record archival, `date string`, `nullable`, `auto now`, `editable`

Relation:

- `Booking` on `booking_id`

## 📈 API Documentation Overview

**REST API**: Detailed documentation available through the OpenAPI standard, including endpoints for users, properties, bookings, and payments.

**GraphQL API**: Provides a flexible query language for retrieving and manipulating data.

## 📌 Endpoints Overview

### REST API Endpoints

#### Users
```py
        GET "/users/" # List all users
        POST "/users/" # Create a new user
        GET "/users/{user_id}/" # Retrieve a specific user
        PUT "/users/{user_id}/" # Update a specific user
        DELETE "/users/{user_id}/" # Delete a specific user
```

#### Properties
```py
        GET "/properties/" # List all properties
        POST "/properties/" # Create a new property
        GET "/properties/{property_id}/" # Retrieve a specific property
        PUT "/properties/{property_id}/" # Update a specific property
        DELETE "/properties/{property_id}/" # Delete a specific property
```

#### Bookings
```py
        GET "/bookings/" # List all bookings
        POST "/bookings/" # Create a new booking
        GET "/bookings/{booking_id}/" # Retrieve a specific booking
        PUT "/bookings/{booking_id}/" # Update a specific booking
        DELETE "/bookings/{booking_id}/" # Delete a specific booking
```

#### Payments
```py
        POST "/payments/" # Process a payment
```

#### Reviews
```py
        GET "/reviews/" # List all reviews
        POST "/reviews/" # Create a new review
        GET "/reviews/{review_id}/" # Retrieve a specific review
        PUT "/reviews/{review_id}/" # Update a specific review
        DELETE "/reviews/{review_id}/" # Delete a specific review
```


## 🔒 API Security

Securing backend APIs is critical to protecting sensitive data, ensuring trust, and maintaining the integrity of the system. Below are the key security measures implemented and why they are essential for this project:

### 1. **Authentication**
- **What it is:** Verifies the identity of a user or service making a request.
- **Implementation:** JWT-based authentication, session cookies, and optional 2FA.
- **Why it matters:** Prevents unauthorized access and ensures only valid users interact with protected endpoints (e.g., login, applications, payments).

### 2. **Authorization**
- **What it is:** Determines what authenticated users are allowed to do.
- **Implementation:** Role-based and permission-based access control (RBAC/PBAC).
- **Why it matters:** Ensures sensitive actions (e.g., approving licenses, accessing admin dashboards) are only performed by authorized roles.

### 3. **Rate Limiting & Throttling**
- **What it is:** Restricts the number of requests a client can make within a time frame.
- **Implementation:** IP-based rate limiting on authentication and public APIs.
- **Why it matters:** Protects the system from brute-force attacks and denial-of-service (DoS) attempts.

### 4. **Data Protection**
- **What it is:** Securing sensitive data in storage and transit.
- **Implementation:** HTTPS/TLS for all requests, database encryption for sensitive fields (e.g., passwords, payment info).
- **Why it matters:** Prevents data leaks, eavesdropping, and exposure of user information.

### 5. **Input Validation & Sanitization**
- **What it is:** Ensures only clean and expected data enters the system.
- **Implementation:** Validation pipes and sanitizers for all user inputs.
- **Why it matters:** Protects against SQL injection, XSS, and other injection-based attacks.

### 6. **Audit Logging**
- **What it is:** Records critical events such as logins, updates, and approvals.
- **Implementation:** AuditTrail service linked to modules and user actions.
- **Why it matters:** Provides accountability, helps trace suspicious activities, and supports compliance requirements.

---

### 🔑 Why Security is Crucial for This Project
- **Protecting User Data:** User profiles, addresses, and IDs must remain private and secure.  
- **Securing Payments:** Financial transactions require strict security to prevent fraud.  
- **Maintaining Trust:** Users and regulators rely on the platform’s integrity.  
- **Preventing Abuse:** Rate limiting and validation prevent malicious usage.  
- **Compliance:** Regulatory and legal standards require strong security controls.




## 🚀 CI/CD Pipeline

### What is CI/CD?
CI/CD stands for **Continuous Integration (CI)** and **Continuous Deployment/Delivery (CD)**.  
It is a set of practices that automate the process of building, testing, and deploying applications.  

- **Continuous Integration (CI):** Ensures that code changes are automatically tested and integrated into the main branch without breaking the application.  
- **Continuous Deployment/Delivery (CD):** Automatically releases tested changes to staging or production environments, ensuring fast and reliable delivery of new features and fixes.  

### Why is CI/CD Important?
- **Faster Development Cycles:** Automates repetitive tasks (build, test, deploy) so developers can focus on writing code.  
- **Improved Quality & Reliability:** Automated tests catch bugs early before they reach production.  
- **Consistency:** Every deployment follows the same automated steps, reducing human error.  
- **Scalability:** Makes it easier to handle frequent updates and multiple environments (dev, staging, production).  
- **Developer Confidence:** Encourages smaller, incremental releases with less risk.  

### Tools for CI/CD
Several tools and technologies can be used to implement the CI/CD pipeline in this project:  

- **GitHub Actions:** Automates builds, tests, and deployments directly from the GitHub repository.  
- **Docker:** Provides containerized environments to ensure consistent builds and deployments across machines.  
- **Docker Compose:** For orchestrating multi-service applications and scaling in production.  
- **Testing:** Runs automated unit and integration tests during the CI process.
- **Cloud Providers (AWS, GCP, Azure, DigitalOcean, Heroku or Vercel):** Hosts the deployed application in a scalable environment.  

---
By implementing a **CI/CD pipeline**, this project ensures smooth, secure, and reliable delivery of features — from commit to production.

## Additional Resources

[System design architecture for hotel booking apps](https://savanna.alxafrica.com/rltoken/k5Hy51xdfKLawAaIbdhC_Q)

[Software development team structure](https://savanna.alxafrica.com/rltoken/aah833YA2Q0orJQ6WfU1iA)

