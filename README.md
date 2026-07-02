# 🚌 Bus Ticket Booking Application

A full-stack web application for searching buses, booking tickets, viewing reservations, and cancelling bookings. Built with Java, Spring Boot, Thymeleaf, Spring Data JPA, and MySQL/PostgreSQL.

Live Link: https://bus-ticket-booking-application-6hwb.onrender.com
## ✨ Features

* View all available buses
* Search buses by source and destination
* Book tickets for a selected bus
* View all booked tickets
* Search tickets by passenger name or travel date
* Cancel ticket bookings
* Store bus and ticket data using JPA and PostgreSQL/MySQL
* Responsive server-rendered UI with Thymeleaf

## 🛠 Tech Stack

### Backend

* Java 17
* Spring Boot 3
* Spring MVC
* Spring Data JPA
* Hibernate
* Maven

### Frontend

* Thymeleaf
* HTML
* CSS

### Database

* MySQL for local development
* PostgreSQL for production deployment

### Deployment

* Docker
* Render

## 📂 Project Structure

```text
Bus-Ticket-Booking-Application/
│
├── src/
│   ├── main/
│   │   ├── java/com/example/BusTicketApplication/
│   │   │   ├── Bus.java
│   │   │   ├── BusController.java
│   │   │   ├── BusRepository.java
│   │   │   ├── Ticket.java
│   │   │   ├── TicketController.java
│   │   │   ├── TicketRepository.java
│   │   │   ├── DataInitializer.java
│   │   │   └── BusTicketApplication.java
│   │   │
│   │   └── resources/
│   │       ├── templates/
│   │       ├── static/css/
│   │       ├── application.properties
│   │       ├── application-dev.properties
│   │       └── application-prod.properties
│   │
├── Dockerfile
├── pom.xml
├── mvnw
└── mvnw.cmd
```

## 🚀 Run Locally

### Prerequisites

* Java 17+
* MySQL Server
* Maven or Maven Wrapper

### 1. Create a MySQL Database

Create a database named:

```sql
CREATE DATABASE bus_ticket_db;
```

### 2. Configure Local Database

Update `src/main/resources/application-dev.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/bus_ticket_db
spring.datasource.username=root
spring.datasource.password=your_mysql_password
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect

spring.thymeleaf.cache=false
server.port=8080
```

### 3. Configure Default Profile

In `src/main/resources/application.properties`, use:

```properties
spring.profiles.default=dev
```

### 4. Start the Application

On Windows:

```bash
mvnw.cmd spring-boot:run
```

On macOS/Linux:

```bash
./mvnw spring-boot:run
```

Open the application:

```text
http://localhost:8080
```

## 🌐 Main Routes

| Feature            | Route                                        |
| ------------------ | -------------------------------------------- |
| Home Page          | `/`                                          |
| View All Buses     | `/buses`                                     |
| Search Buses       | `/buses/search?source=City&destination=City` |
| View All Tickets   | `/tickets`                                   |
| Add Ticket Form    | `/tickets/add`                               |
| Save Ticket        | `POST /tickets/add`                          |
| Search Tickets     | `/tickets/search`                            |
| Cancel Ticket Page | `/tickets/cancel`                            |
| Cancel Ticket      | `POST /tickets/cancel/{id}`                  |

## 🗃 Data Models

### Bus

Each bus includes:

* Bus name
* Bus number
* Source
* Destination
* Ticket price
* Departure time
* Arrival time

### Ticket

Each ticket includes:

* Passenger name
* WhatsApp number
* Travel date
* Selected bus

## 🐳 Docker Support

The project includes a Dockerfile for containerized deployment.

Build the image:

```bash
docker build -t bus-ticket-booking-app .
```

Run the container:

```bash
docker run -p 8080:8080 bus-ticket-booking-app
```

## ☁️ Render Deployment

For production deployment on Render, use PostgreSQL and set these environment variables in your Render Web Service:

```env
SPRING_PROFILES_ACTIVE=prod
DATABASE_URL=jdbc:postgresql://your-render-internal-host:5432/your_database_name
DATABASE_USERNAME=your_database_username
DATABASE_PASSWORD=your_database_password
```

Your `application-prod.properties` should contain:

```properties
spring.datasource.url=${DATABASE_URL}
spring.datasource.username=${DATABASE_USERNAME}
spring.datasource.password=${DATABASE_PASSWORD}
spring.datasource.driver-class-name=org.postgresql.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=false
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect

spring.thymeleaf.cache=false
server.port=${PORT:8080}
```

## 🎯 Development Highlights

* MVC architecture with Spring Boot
* CRUD-style ticket booking workflow
* Search functionality for buses and tickets
* JPA entity relationships between buses and tickets
* Thymeleaf-based dynamic pages
* MySQL local development configuration
* PostgreSQL production configuration
* Docker-ready deployment setup

## 📌 Project Status

Completed core implementation for bus search, ticket booking, ticket search, ticket listing, and cancellation.

## 👨‍💻 Author

**Virendra Sonar**
Java Full-Stack Developer

Built using Java, Spring Boot, Spring Data JPA, Thymeleaf, MySQL, PostgreSQL, HTML, and CSS.
