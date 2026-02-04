# User Management API

A RESTful API for user management built with Spring Boot and MongoDB.

## Features

- Create, Read, Update, Delete (CRUD) operations for users
- Input validation
- Error handling with meaningful responses
- Docker support

## Tech Stack

- Java 17
- Spring Boot 3.2.2
- Spring Data MongoDB
- Maven

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/users | List all users |
| GET | /api/users/{id} | Get a user by ID |
| POST | /api/users | Create a new user |
| PUT | /api/users/{id} | Update a user |
| DELETE | /api/users/{id} | Delete a user |

## User Model

```json
{
  "id": "string",
  "name": "string",
  "email": "string",
  "address": "string",
  "createdAt": "datetime",
  "updatedAt": "datetime"
}
```

## Running Locally

### Prerequisites

- Java 17+
- Maven 3.6+
- MongoDB

### Run the application

```bash
# Set MongoDB URI (optional, defaults to mongodb://localhost:27017/userdb)
export MONGODB_URI=mongodb://localhost:27017/userdb

# Build and run
mvn spring-boot:run
```

## Docker

### Build the image

```bash
docker build -t user-management-api .
```

### Run with Docker

```bash
docker run -p 8080:8080 -e MONGODB_URI=mongodb://host.docker.internal:27017/userdb user-management-api
```

### Docker Compose (with MongoDB)

```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - MONGODB_URI=mongodb://mongo:27017/userdb
    depends_on:
      - mongo

  mongo:
    image: mongo:7
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db

volumes:
  mongo-data:
```

## Example Requests

### Create a user

```bash
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"name": "John Doe", "email": "john@example.com", "address": "123 Main St"}'
```

### Get all users

```bash
curl http://localhost:8080/api/users
```

### Get a user by ID

```bash
curl http://localhost:8080/api/users/{id}
```

### Update a user

```bash
curl -X PUT http://localhost:8080/api/users/{id} \
  -H "Content-Type: application/json" \
  -d '{"name": "John Updated", "email": "john.updated@example.com", "address": "456 New St"}'
```

### Delete a user

```bash
curl -X DELETE http://localhost:8080/api/users/{id}
```
