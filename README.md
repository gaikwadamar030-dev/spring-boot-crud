# Student Management REST API

A guided Java backend practice project (starter code). Learn the code, run tests and add your own features before presenting it as portfolio work.

## Stack
Java 17, Spring Boot 3.5, Maven, Spring Data JPA, Hibernate, H2 and optional MySQL.

## Run locally
Install JDK 17 and Maven 3.6.3 or newer. Open this folder in VS Code, then open Terminal:
```sh
java -version
mvn -version
mvn test
mvn spring-boot:run
```
The first run requires internet access to download dependencies. The default H2 database is in memory; data disappears when the app stops. The server listens only on localhost:8080. No login or production security is implemented; use only fictional data and do not expose it publicly.

## REST API
| Method | URL | Result |
|---|---|---|
| POST | /api/students | Create (201) |
| GET | /api/students | List (200) |
| GET | /api/students/{id} | Find (200 or 404) |
| PUT | /api/students/{id} | Update (200 or 404) |
| DELETE | /api/students/{id} | Delete (204 or 404) |

POST/PUT JSON body:
```json
{"name":"Demo Student","email":"demo@example.com","course":"CSE"}
```
Use Postman (Content-Type: application/json) with `http://localhost:8080/api/students`. Use the returned id for subsequent requests. Invalid input returns HTTP 400.

## Optional MySQL
Create a dedicated `student_crud` database in MySQL Workbench. In PowerShell set your local credentials:
```powershell
$env:DB_USER = "your_mysql_user"
$env:DB_PASSWORD = "your_mysql_password"
$env:SPRING_PROFILES_ACTIVE = "mysql"
mvn spring-boot:run
```
The optional DB_URL defaults to jdbc:mysql://localhost:3306/student_crud. Never commit passwords. Hibernate schema update is for local learning only.

## Architecture
Controller -> Service -> Repository -> Database

## Your next improvements
- Search students by course.
- Add pagination and sorting.
- Add a unique email constraint and handle duplicate emails.
- Add more tests and your own Postman screenshots.
- Document what you implemented yourself and what you learned.
