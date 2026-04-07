# Experiment 7 - Spring Boot RBAC Backend

This project implements role-based authorization using Spring Boot and Spring Security.
It includes public, user-protected, and admin-protected endpoints.

## Features

- Spring Security authentication using HTTP Basic Auth
- In-memory H2 database for demo data
- `ROLE_USER` and `ROLE_ADMIN` access control
- Protected endpoints with correct `401` and `403` responses

## Running the application

1. Open the project in your IDE or terminal.
2. Run:
   ```bash
   mvn spring-boot:run
   ```
3. Open: `http://localhost:8080`

## Demo users

- user1 / user123 → ROLE_USER
- admin1 / admin123 → ROLE_ADMIN

## API endpoints

- `GET /api/public/hello` – public access
- `GET /api/user/profile` – requires USER or ADMIN
- `GET /api/admin/dashboard` – requires ADMIN

## Postman test cases

1. Public endpoint without auth → `200 OK`
2. `user1` accessing `/api/user/profile` → `200 OK`
3. `user1` accessing `/api/admin/dashboard` → `403 Forbidden`
4. `admin1` accessing `/api/admin/dashboard` → `200 OK`
5. No auth accessing `/api/user/profile` → `401 Unauthorized`

## Project structure

- `src/main/java/com/example/experiment7/config`
- `src/main/java/com/example/experiment7/controller`
- `src/main/java/com/example/experiment7/entity`
- `src/main/java/com/example/experiment7/repository`
- `src/main/java/com/example/experiment7/service`
- `src/main/resources/application.properties`

## Screenshots

Place your screenshots under a `screenshots/` folder.
Recommended:
- `01-login-success.png`
- `02-user-endpoint-success.png`
- `03-admin-endpoint-success.png`
- `04-access-denied.png`
