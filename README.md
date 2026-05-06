# Blog API – Spring Boot REST Application

Blog API is a simple backend application built with Java and Spring Boot. The application provides REST endpoints for managing blog articles, authors and comments. It was created as a backend assignment and is intended to demonstrate basic Java backend development skills, including REST API design, layered architecture, Hibernate persistence, transaction handling, exception handling and working with an embedded database.

The project allows users to create, retrieve, search and delete articles. It also supports adding comments to articles, retrieving comments, deleting comments, listing authors and displaying basic author statistics. Besides the main web application, the project also contains a standalone article ingester that can import articles from a text file.

## Technologies Used

- Java 17
- Spring Boot
- Spring MVC
- Hibernate
- HSQLDB
- Maven
- REST API
- JSON

## Main Features

- REST API for blog articles
- Create new articles
- Retrieve all articles
- Retrieve article by ID
- Search articles by text
- Delete articles
- Add comments to articles
- Retrieve comments by ID
- Delete comments
- List all authors
- Display author statistics
- Import articles from a text file
- Embedded file-based HSQLDB database
- Hibernate-based persistence
- Custom exception handling
- Layered backend architecture

## Project Architecture

The application follows a simple layered architecture:
HTTP Request ↓ Controller ↓ Service ↓ DAO ↓ Hibernate ↓ HSQLDB Database


The controller layer is responsible for handling HTTP requests and returning responses. The service layer contains business logic and transaction boundaries. The DAO layer handles database operations. Hibernate is used for object-relational mapping and communication with the database. The database is an embedded HSQLDB database stored locally in project files.

## Project Structure

    src/main/java/sk/ness/academy
    ├── config        # Database and Hibernate configuration
    ├── controller    # REST controllers
    ├── dao           # Data access layer
    ├── domain        # Hibernate entities
    ├── dto           # Data transfer objects
    ├── exception     # Custom exceptions and exception handler
    ├── service       # Business logic layer
    ├── AssignmentApplication.java
    └── ArticleIngester.java

## Database

The application uses an embedded file-based HSQLDB database. Hibernate automatically creates and updates database tables based on the domain entities. This makes the project easy to run locally without installing an external database server.

The database is stored in local files such as:

    mydb.properties
    mydb.script

Hibernate is configured to update the database schema automatically when the application starts. This means that missing tables or columns can be created based on the entity classes.

## API Endpoints

### Articles

| Method | Endpoint | Description |
|---|---|---|
| GET | `/articles` | Returns all articles |
| GET | `/articles/{articleId}` | Returns article by ID |
| GET | `/articles/search/{searchText}` | Searches articles by text |
| PUT | `/articles` | Creates a new article |
| DELETE | `/articles/{articleId}` | Deletes article by ID |

### Comments

| Method | Endpoint | Description |
|---|---|---|
| PUT | `/articles/{articleId}/comments` | Adds a comment to an article |
| GET | `/comments/{commentId}` | Returns comment by ID |
| DELETE | `/comments/{commentId}` | Deletes comment by ID |

### Authors

| Method | Endpoint | Description |
|---|---|---|
| GET | `/authors` | Returns all authors |
| GET | `/authors/stats` | Returns author statistics |

## Example Requests

### Create Article

    PUT http://localhost:8080/articles
    Content-Type: application/json

    {
      "author": "John Doe",
      "title": "My First Article",
      "text": "This is the content of the article."
    }

### Get All Articles

    GET http://localhost:8080/articles

### Get Article By ID

    GET http://localhost:8080/articles/1

### Search Articles

    GET http://localhost:8080/articles/search/java

### Add Comment

    PUT http://localhost:8080/articles/1/comments
    Content-Type: application/json

    {
      "author": "Jane Doe",
      "text": "Great article!"
    }

### Get Comment By ID

    GET http://localhost:8080/comments/1

### Get All Authors

    GET http://localhost:8080/authors

### Get Author Statistics

    GET http://localhost:8080/authors/stats

## How to Run

### Prerequisites

Before running the project, make sure you have installed:

- Java 17
- Maven

The project also contains Maven Wrapper files, so Maven does not need to be installed globally if you use the wrapper.

### Run on Linux or macOS

    ./mvnw spring-boot:run

### Run on Windows

    mvnw.cmd spring-boot:run

After the application starts, the API will be available at:

    http://localhost:8080

## Application Runners

The project contains two runnable entry points.

The first one is the main Spring Boot application:

    sk.ness.academy.AssignmentApplication

This starts the full web application, including the embedded web server and REST API.

The second one is the article ingester:

    sk.ness.academy.ArticleIngester

This runner starts only the required application context and imports articles from:

    articles_to_ingest.txt

This demonstrates that the service layer can be reused outside of the REST API.

## Testing the API

The API can be tested without a frontend using tools such as:

- Postman
- IntelliJ HTTP Client
- curl
- REST Assured

Example using curl:

    curl http://localhost:8080/articles

Example for creating an article using curl:

    curl -X PUT http://localhost:8080/articles \
      -H "Content-Type: application/json" \
      -d '{
        "author": "John Doe",
        "title": "My First Article",
        "text": "This is the content of the article."
      }'

## What This Project Demonstrates

This project demonstrates my understanding of backend development with Java and Spring Boot. It shows that I can design and implement REST endpoints, structure an application into multiple layers, work with Hibernate ORM, create DAO and service layers, handle transactions, process JSON requests and responses, work with an embedded database and implement custom exception handling.

The project also demonstrates basic practical backend workflow, including running the application locally, testing endpoints manually, persisting data and separating responsibilities between controllers, services and data access objects.

## Possible Future Improvements

Possible future improvements include adding unit and integration tests, replacing manual DAO implementation with Spring Data JPA, adding request validation with Bean Validation, improving DTO usage, adding Swagger/OpenAPI documentation, adding Docker support, adding PostgreSQL support, implementing pagination and sorting, and adding authentication and authorization.
```

