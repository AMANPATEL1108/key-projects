# School Management System

A full-stack school management platform built with an Angular frontend
and a Spring Boot microservices backend. The application brings together
user identity and profile management, school administration, academic
setup, attendance, timetables, and supporting communication services.

## Key Features

### User accounts and profiles

-   User registration, login, and JWT-based authentication.
-   Email verification and password setup workflow.
-   Forgot-password and password-reset flow using time-limited reset
    tokens.
-   Profile management, profile-image upload/retrieval/deletion, and
    current/permanent address management.
-   Mobile-number verification through SMS OTP.

### School administration

-   Create and manage schools, academic years, classes, sections, and
    subjects.
-   Manage students and staff.
-   Maintain student enrolments, parent-student relationships,
    class-teacher assignments, and subject-teacher assignments.
-   Record student attendance and staff attendance, including bulk
    attendance endpoints.
-   Create and manage timetables.
-   School context, member lookup, role assignments, and
    capability-based access checks.

### Supporting services

-   Address reference data for countries, states, and cities, with
    location validation and resolution.
-   Dedicated email service for email-verification and password-reset
    messages.
-   Dedicated OTP service using Twilio Verify for sending and checking
    SMS verification codes.
-   API Gateway for routing frontend requests to backend services.
-   Eureka service discovery for local/microservice registration and
    discovery.

## Architecture

The backend is split into independently deployable services:

  -----------------------------------------------------------------------
  Service                             Responsibility
  ----------------------------------- -----------------------------------
  **API-GATEWAY**                     Central entry point; routes API
                                      requests to backend services.

  **EUREKA-SERVER**                   Service registry and discovery for
                                      the local environment.

  **USER-SERVICE**                    Registration, login, JWT
                                      issuance/validation support, user
                                      profiles, addresses, and
                                      document/profile-image operations.

  **SCHOOL-SERVICE**                  School, academic, student, staff,
                                      attendance, timetable, membership,
                                      and role-management features.

  **ADDRESS-SERVICE**                 Country, state, and city reference
                                      data, plus location
                                      validation/resolution.

  **EMAIL-SERVICE**                   Sends email-verification and
                                      password-reset emails through the
                                      Gmail API.

  **MOBILE-OTP-SERVICE**              Sends and verifies SMS OTPs using
                                      Twilio Verify.

  **FRONTEND**                        Angular single-page application for
                                      account and school workflows.
  -----------------------------------------------------------------------

### Request flow

1.  The Angular application sends API requests to the API Gateway.
2.  The Gateway routes requests to the relevant backend service.
3.  In the local environment, services register with and discover one
    another through Eureka.
4.  The User Service authenticates users and issues JWT bearer tokens.
5.  Protected backend endpoints validate the JWT; service-to-service
    internal endpoints use a shared internal API key.
6.  User Service communicates with the Email, OTP, and Address services
    for supporting workflows. School Service also integrates with
    Address Service for location data.

The production Gateway configuration supports direct service URLs and
can disable Eureka discovery, while the local configuration uses
Eureka-based routing.

## Technology Stack

**Frontend** - Angular 22 - TypeScript - RxJS - HTML / SCSS

**Backend** - Java 25 - Spring Boot 4.1.1 - Spring Cloud 2025.1.3 -
Spring MVC - Spring Cloud Gateway (WebFlux) - Spring Data JPA /
Hibernate - Spring Security - JWT (JJWT) - OpenFeign - Netflix Eureka

**Data and integrations** - PostgreSQL - Twilio Verify - Gmail API -
Cloudinary (user-service dependency for media handling)

**Build tools** - Maven - npm / Angular CLI

## Security and Design

-   Stateless API authentication with JWT bearer tokens.
-   BCrypt password hashing.
-   Protected routes and capability-based school access checks in the
    frontend, with backend school access/context and role functionality.
-   Internal API-key protection for selected service-to-service
    endpoints.
-   Configurable CORS allow-list at the API Gateway.
-   Separate PostgreSQL database configuration for User, School, and
    Address services.
-   DTOs, service interfaces/implementations, repositories, and mappers
    to keep application layers separated.
-   Centralized exception handling in supporting services.

## Project Structure

The supplied source is organized as separate service projects:

``` text
project/
├── API-GATWAY/
├── EUREKA/
├── User-Service/
├── School-Service/
├── ADDRESS_SERVICE/
├── Email-Service/
├── OTP-Service/
└── FRONTEND/
```

The folder names above reflect the uploaded project archives; adjust
them to match the names in your Git repository.

## Local Setup

### Prerequisites

-   Java 25
-   Maven
-   Node.js and npm compatible with the Angular CLI version in the
    frontend
-   PostgreSQL
-   Twilio Verify credentials (for SMS OTP)
-   Gmail API OAuth credentials (for email delivery)

### Backend configuration

Each service reads its configuration from its own
`application.properties` or YAML file and supports environment-variable
overrides. Configure, as applicable:

-   PostgreSQL connection URL, username, and password for User, School,
    and Address services.
-   `JWT_SECRET` and `JWT_EXPIRATION_MS` for token signing and expiry.
-   `EUREKA_URL` and `EUREKA_ENABLED` for service discovery.
-   `INTERNAL_API_KEY` consistently across services that communicate
    through protected internal endpoints.
-   `ADDRESS_SERVICE_URL`, `USER_SERVICE_URL`, `SCHOOL_SERVICE_URL`,
    `EMAIL_SERVICE_URL`, `OTP_SERVICE_URL`, and `EUREKA_SERVER_URL`
    where required by the deployment profile.
-   Twilio Verify credentials and Gmail API client/refresh-token
    settings.
-   `CORS_ALLOWED_ORIGINS` for the deployed frontend origin(s).

Do not commit real credentials, tokens, database passwords, or
production signing keys. Use environment variables or a secrets manager.
Replace all development-only defaults before deployment.

### Start the services

The exact startup order and commands depend on your local environment. A
typical sequence is:

1.  Start PostgreSQL and create the databases configured for the
    services.
2.  Start the Eureka Server.
3.  Start Address, Email, OTP, User, and School services with their
    environment variables configured.
4.  Start the API Gateway.
5.  Start the Angular frontend.

For each Spring Boot service, run from that service's project directory:

``` bash
mvn spring-boot:run
```

For the Angular frontend, run from the frontend project directory:

``` bash
npm install
npm start
```

The frontend development server is configured through Angular CLI; the
Gateway's default local CORS origin is `http://localhost:4200`.

## Notes

-   The project archives do not include a root-level orchestration file
    or a single consolidated deployment guide. Add your actual
    repository-specific startup instructions, service URLs, screenshots,
    and deployment links here.
-   Configure external credentials before testing email and SMS
    workflows.
-   Confirm database names, ports, environment variables, and service
    startup order against your own deployment setup.
