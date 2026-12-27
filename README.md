# TaskConnect

A Java web application for listing services and managing bookings. Customers can sign up, browse services and track or cancel bookings from a dashboard.

**Stack** · Java 21, Spring Boot, Spring Data JPA, Thymeleaf and MySQL

## Run locally

1. Install JDK 21 and MySQL. Create an empty development database and a user with access to it.
2. Set `SPRING_DATASOURCE_URL` to your JDBC URL (for example, `jdbc:mysql://localhost:3306/taskconnect`), `SPRING_DATASOURCE_USERNAME` to your local user and `TASKCONNECT_DB_PASSWORD` to its password in your shell or IDE. Use a development database because Hibernate updates the schema at startup.
3. Run `sh mvnw spring-boot:run` on macOS/Linux or `mvnw.cmd spring-boot:run` on Windows. Check the startup log for the local port.

## Explore the code

- [Controllers](src/main/java/com/project/TaskConnect/Controller) handle authentication, jobs and dashboard actions.
- [Templates](src/main/resources/templates) contain the pages rendered by Thymeleaf.
- [Project report](TaskConnect-Report.pdf) describes the project in more detail.

## Manual test checklist

Register a test user, sign in and make a booking. Reload the dashboard to check persistence. Cancel the booking, then check the updated state from a fresh session. Repeat with invalid credentials and a second account to test error handling and access boundaries.
