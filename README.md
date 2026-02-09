# Item Management REST API

## Overview
This project is a simple Java Spring Boot RESTful API for managing a collection of items,
similar to an e-commerce application like Flipkart.

The application provides REST APIs to add an item and fetch an item by its ID.
All data is stored in memory using an ArrayList as per the assignment requirement.

---

## Technologies Used
- Java 17
- Spring Boot
- Spring Web
- Spring Validation
- REST API

---

## How to Run the Application

### Prerequisites
- Java 17 or above
- Maven
- Any Java IDE (IntelliJ IDEA / Eclipse)

### Steps
1. Clone or download the project
2. Open the project in your IDE
3. Run the main class:
   ItemApiApplication.java
4. Application will start on:
   http://localhost:8080

---

## API Endpoints

### 1. Add Item
POST /api/items

Headers:
Content-Type: application/json

Request Body:
{
  "name": "iPhone 15",
  "description": "Apple smartphone",
  "price": 79999
}

Success Response (201 Created):
{
  "success": true,
  "message": "Item added successfully",
  "data": {
    "id": 1,
    "name": "iPhone 15",
    "description": "Apple smartphone",
    "price": 79999
  }
}

Validation Error Response (400 Bad Request):
{
  "success": false,
  "message": "name: Item name is required, price: Price must be greater than zero",
  "data": null
}

---

### 2. Get Item by ID
GET /api/items/{id}

Example:
GET /api/items/1

Success Response (200 OK):
{
  "success": true,
  "message": "Item fetched successfully",
  "data": {
    "id": 1,
    "name": "iPhone 15",
    "description": "Apple smartphone",
    "price": 79999
  }
}

Not Found Response (404 Not Found):
{
  "success": false,
  "message": "Item not found with id: 5",
  "data": null
}

---

## Input Validation
- Name is mandatory and cannot be blank
- Description is mandatory and cannot be blank
- Price is mandatory and must be greater than zero

Input validation is implemented using Spring Boot Bean Validation.
Validation errors are handled globally and returned with meaningful messages.

---

## Implementation Details
- RESTful APIs built using Spring Web
- Service layer uses interface and implementation pattern
- In-memory data storage using ArrayList
- Standard API response format with success, message, and data
- Global exception handling using @RestControllerAdvice

---

## Deployment (Demo)

Note: Java Spring Boot applications cannot be deployed on Vercel or Netlify.

Recommended hosting platforms:
- Render
- Railway

Deployment steps (Render):
1. Push the project to GitHub
2. Login to https://render.com
3. Create a new Web Service
4. Connect the GitHub repository
5. Set build command:
   ./mvnw clean install
6. Set start command:
   java -jar target/*.jar
7. Use port 8080 and deploy

After deployment, a public URL will be generated to access the API.

---

## Testing

POST API:
http://localhost:8080/api/items

GET API:
http://localhost:8080/api/items/1

---

## Notes
- Data is stored in memory and resets when the application restarts
- No database is used as per the assignment requirement

---

## Author
Rupali Gupta
