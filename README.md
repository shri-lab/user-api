
# User API

This is a simple Spring Boot project for managing users. You can create, read, update, and delete users using REST APIs.

---

## Features

- Create a new user
- Get all users
- Get a user by ID
- Update a user by ID
- Delete a user by ID

---

## Technologies

- Java 24
- Spring Boot 4.0.1
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- Postman for testing

---

## Setup

1. Clone the project:

```bash
git clone <your-repo-url>
cd user-api
````

2. Create a MySQL database:

```sql
CREATE DATABASE userdb;
```

3. Update `application.properties` with your database details:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/userdb
spring.datasource.username=root
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
```

---

## Running the Project

### Option 1: Run from IDE (Recommended)

* Open the project in IntelliJ IDEA.
* Navigate to `UserApiApplication.java`.
* Click **Run**.
  The server will start at:

```
http://localhost:8080/api/users
```

### Option 2: Run via Maven

```bash
mvn spring-boot:run
```

---

## API Endpoints

| Method | Endpoint          | Description       |
| ------ | ----------------- | ----------------- |
| POST   | `/api/users`      | Create a new user |
| GET    | `/api/users`      | Get all users     |
| GET    | `/api/users/{id}` | Get user by ID    |
| PUT    | `/api/users/{id}` | Update user by ID |
| DELETE | `/api/users/{id}` | Delete user by ID |

**Example JSON to create a user:**

```json
{
    "name": "Aman Kumar",
    "email": "aman.kumar@example.com",
    "age": 25
}
```

---

## Notes

* User age must be 18 or above.
* Email is unique.
* Can test APIs using Postman.
* Make sure MySQL is running.

---

**Author:** Shrishti Agarwal

**Internship Task:** Spring Boot User API


