# Feature-Based Management System

A full-stack, feature-based management platform built with **Angular and Spring Boot microservices**. Its modular approach is intended to support different management domains and workflows, such as **school, college, hotel, and hospital management**, rather than being limited to a single type of organization.

The backend separates common capabilities—user authentication, profiles, address handling, email, OTP verification, API routing, and service discovery—into independent services. Domain-specific features can be organized and extended independently.

## Live Demo

- **Frontend:** https://management-frontend.amanpatel2482.workers.dev/

### Backend Services (Render)

| Service | Live URL |
|---|---|
| API Gateway | https://management-api-gateway.onrender.com |
| Eureka Server | https://management-eureka-server.onrender.com |
| User Service | https://management-user-service-pklp.onrender.com |
| School Service | https://management-school-service.onrender.com |
| Address Service | https://management-address-service.onrender.com |
| Email Service | https://management-email-service.onrender.com |
| Mobile OTP Service | https://management-mobile-otp-service.onrender.com |

### Important: Backend Startup / Free Hosting Notice

The frontend is hosted separately. The backend services above are hosted on Render's free instances, which may spin down after a period of inactivity.

When services are inactive, the first request may take approximately **3 minutes** while an instance starts. To test the live application:

1. Open **each backend service URL** in the table above, one by one.
2. Wait for each service to wake up and respond.
3. After all backend services have started, open or refresh the frontend.
4. Try the application features.

Opening only the frontend or API Gateway may not start every dependent backend service. Please allow a few minutes for inactive services to become available. Because the backend runs on free hosting instances, API requests may also be slower than usual, especially on the first request after inactivity. Response times can vary while the free instances wake up and process requests.

**OTP limitation:** The current Twilio Verify free/test configuration is restricted to the project owner's verified phone number. OTP delivery to other phone numbers may not work.

## Main Features

- User registration, login, JWT authentication, and profile management.
- Email verification and password reset using time-limited reset tokens.
- Mobile number verification using Twilio Verify OTP.
- Modular management features and domain-specific workflows.
- Current backend domain service includes school-related functionality such as academic years, classes, sections, subjects, students, staff, attendance, and timetables.
- Address lookup and validation.
- Inter-service communication using OpenFeign, with Eureka service discovery and API Gateway routing.

## Architecture

The application uses an Angular frontend and independently deployable Spring Boot services:

- **API Gateway:** Central entry point and request routing.
- **Eureka Server:** Service registration and discovery.
- **User Service:** Authentication, user accounts, profiles, and account workflows.
- **School Service:** School and academic workflows, student/staff management, attendance, and timetables.
- **Address Service:** Country, state, and city data and address validation.
- **Email Service:** Email verification and password-reset emails through Gmail API.
- **Mobile OTP Service:** SMS OTP sending and verification through Twilio Verify.

The modular architecture can be extended with domain-specific services and features for use cases such as college, hotel, and hospital management.

## Technology Stack

**Frontend**
- Angular 22
- TypeScript, RxJS
- HTML, SCSS

**Backend**
- Java 25 (JDK 25)
- Spring Boot 4.1.1
- Spring Cloud 2025.1.3
- Spring MVC, Spring Cloud Gateway (WebFlux)
- Spring Data JPA, Hibernate
- Spring Security, JWT (JJWT)
- OpenFeign, Netflix Eureka

**Database and Integrations**
- PostgreSQL
- Gmail API (email delivery)
- Twilio Verify (mobile OTP)
- Cloudinary (media handling dependency in User Service)

**Build Tools**
- Maven
- npm, Angular CLI
