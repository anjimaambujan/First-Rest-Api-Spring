# TASK 2 – REST API Application

## Project Description

This application is a REST API backend built using Spring Boot.

The application demonstrates:

* REST API development
* CRUD operations
* Swagger/OpenAPI documentation
* Exception handling
* HTTP methods (GET, POST, PUT, DELETE)
* H2 Database integration

---

# Dependencies

* Spring Web
* Spring Data JPA
* H2 Database
* Spring Boot DevTools

---

# Project Structure

```text
## Project Structure

src
└── main
    ├── java
    │   └── pl
    │       └── edu
    │           └── vistula
    │               └── firstrestapispring
    │
    │                   ├── FirstRestApiSpringApplication.java
    │                   │
    │                   ├── product
    │                   │   │
    │                   │   ├── api
    │                   │   │   ├── ProductController.java
    │                   │   │   │
    │                   │   │   ├── request
    │                   │   │   │   └── ProductRequest.java
    │                   │   │   │
    │                   │   │   └── response
    │                   │   │       └── ProductResponse.java
    │                   │   │
    │                   │   ├── domain
    │                   │   │   └── Product.java
    │                   │   │
    │                   │   ├── repository
    │                   │   │   └── ProductRepository.java
    │                   │   │
    │                   │   ├── service
    │                   │   │   └── ProductService.java
    │                   │   │
    │                   │   └── support
    │                   │       ├── ProductMapper.java
    │                   │       │
    │                   │       └── exception
    │                   │           ├── ProductExceptionSupplier.java
    │                   │           └── ProductNotFoundException.java
    │                   │
    │                   └── shared
    │                       └── api
    │                           └── response
    │                               └── ErrorMessageResponse.java
    │
    └── resources
        └── application.properties
```

---

# API Endpoints

## 1. Create Product

### POST

```text
POST /api/v1/products
```

### Request Body

```json
{
  "name": "First product"
}
```

### Response

```json
{
  "id": 1,
  "name": "First product"
}
```

Status:

```text
201 CREATED
```
## Screenshot

![POST](screenshots/post.png)


---

## 2. Get Product By ID

### GET

```text
GET /api/v1/products/{id}
```

Example:

```text
GET /api/v1/products/1
```

### Response

```json
{
  "id": 1,
  "name": "First product"
}
```

Status:

```text
200 OK
```
## Screenshot

![GET](screenshots/get.png)

---

## 3. Update Product

### PUT

```text
PUT /api/v1/products/{id}
```

### Request Body

```json
{
  "name": "Updated product",
  "id": 1
}
```

### Response

```json
{
  "id": 1,
  "name": "Updated product"
}
```
## Screenshot

![PUT](screenshots/put.png)
---

## 4. Get All Products

### GET

```text
GET /api/v1/products
```

### Response

```json
[
  {
    "id": 1,
    "name": "Updated product"
  }
]
```
## Screenshot

![GET](screenshots/get.png)

---

## 5. Delete Product

### DELETE

```text
DELETE /api/v1/products/{id}
```

Example:

```text
DELETE /api/v1/products/1
```

Status:

```text
204 NO CONTENT
```
## Screenshot

![DELETE](screenshots/delete.png)
---

# Swagger UI

Swagger UI was added using:

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.0.4</version>
</dependency>
```

Swagger URL:

```text
localhost:8080/swagger-ui/index.html
```

API Documentation:

```text
localhost:8080/v3/api-docs
```



---

# Exception Handling

Custom exception handling was implemented using:

* ProductNotFoundException
* ProductExceptionAdvisor
* ErrorMessageResponse

This ensures that invalid requests return proper HTTP responses instead of generic server errors.

---

# H2 Database Configuration

application.properties

```properties
spring.h2.console.enabled=true
spring.h2.console.path=/console
spring.datasource.url=jdbc:h2:mem:testdb
```

H2 Console:

```text
http://localhost:8080/console
```
## Screenshot

![H2](screenshots/h2.png)

![H2](screenshots/h2database.png)


---

# Testing

The application was tested using:

* Postman
* Swagger UI
* Browser requests

All CRUD operations were verified successfully.

---

# GitHub Repository

The project should be uploaded to GitHub together with:

* Source code
* README.md
* .gitignore file

As required in the assignment instructions.

-