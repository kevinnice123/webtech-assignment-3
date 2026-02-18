# Spring Boot RESTful API Assignment

This project contains all 5 questions plus the bonus question for the Spring Boot RESTful API assignment.

## Project Structure

```
src/main/java/com/restapi/
├── RestfulApiApplication.java (Main Application)
├── library/
│   ├── controller/BookController.java
│   └── model/Book.java
├── student/
│   ├── controller/StudentController.java
│   └── model/Student.java
├── restaurant/
│   ├── controller/MenuController.java
│   └── model/MenuItem.java
├── ecommerce/
│   ├── controller/ProductController.java
│   └── model/Product.java
├── task/
│   ├── controller/TaskController.java
│   └── model/Task.java
└── userprofile/
    ├── controller/UserProfileController.java
    └── model/UserProfile.java, ApiResponse.java
```

## How to Run

1. Make sure you have Java 17 or higher installed
2. Navigate to the project directory
3. Run: `mvn spring-boot:run`
4. The application will start on `http://localhost:8080`

## Question 1: Library Book Management API

### Endpoints

#### GET /api/books
Get all books
```json
Response: 200 OK
[
  {
    "id": 1,
    "title": "Clean Code",
    "author": "Robert Martin",
    "isbn": "978-0132350884",
    "publicationYear": 2008
  }
]
```
<img width="953" height="488" alt="Image" src="https://github.com/user-attachments/assets/97242b18-addb-4c87-9eb3-44501bf5a176" />
#### GET /api/books/{id}
Get book by ID
```
Example: GET /api/books/1
Response: 200 OK or 404 Not Found
```

#### GET /api/books/search?title={title}
Search books by title
```
Example: GET /api/books/search?title=clean
Response: 200 OK
```

#### POST /api/books
Add a new book
```json
Request Body:
{
  "title": "Design Patterns",
  "author": "Gang of Four",
  "isbn": "978-0201633610",
  "publicationYear": 1994
}
Response: 201 Created
```


#### DELETE /api/books/{id}
Delete a book
```
Example: DELETE /api/books/1
Response: 204 No Content or 404 Not Found
```

---
<img width="944" height="494" alt="Image" src="https://github.com/user-attachments/assets/33cee6f1-610e-43a1-864a-0978b5889f8c" />

## Question 2: Student Registration API

### Endpoints

#### GET /api/students
Get all students
```
Response: 200 OK
```

#### GET /api/students/{studentId}
Get student by ID
```
Example: GET /api/students/1
Response: 200 OK or 404 Not Found
```

#### GET /api/students/major/{major}
Get students by major
```
Example: GET /api/students/major/Computer Science
Response: 200 OK
```

#### GET /api/students/filter?gpa={minGpa}
Filter students by minimum GPA
```
Example: GET /api/students/filter?gpa=3.5
Response: 200 OK
```

#### POST /api/students
Register a new student
```json
Request Body:
{
  "firstName": "Alice",
  "lastName": "Johnson",
  "email": "alice@email.com",
  "major": "Computer Science",
  "gpa": 3.7
}
Response: 201 Created
```


#### PUT /api/students/{studentId}
Update student information
```json
Request Body:
{
  "firstName": "Alice",
  "lastName": "Johnson",
  "email": "alice.j@email.com",
  "major": "Computer Science",
  "gpa": 3.8
}
Response: 200 OK or 404 Not Found
```

---

## Question 3: Restaurant Menu API

### Endpoints

#### GET /api/menu
Get all menu items
```
Response: 200 OK
```

#### GET /api/menu/{id}
Get menu item by ID
```
Example: GET /api/menu/1
Response: 200 OK or 404 Not Found
```

#### GET /api/menu/category/{category}
Get items by category
```
Example: GET /api/menu/category/Appetizer
Response: 200 OK
```

#### GET /api/menu/available?available={true/false}
Get available/unavailable items
```
Example: GET /api/menu/available?available=true
Response: 200 OK
```

#### GET /api/menu/search?name={name}
Search menu items by name
```
Example: GET /api/menu/search?name=chicken
Response: 200 OK
```

#### POST /api/menu
Add new menu item
```json
Request Body:
{
  "name": "Pizza Margherita",
  "description": "Classic Italian pizza",
  "price": 11.99,
  "category": "Main Course",
  "available": true
}
Response: 201 Created
```

#### PUT /api/menu/{id}/availability
Toggle item availability
```
Example: PUT /api/menu/1/availability
Response: 200 OK or 404 Not Found
```

#### DELETE /api/menu/{id}
Remove menu item
```
Example: DELETE /api/menu/1
Response: 204 No Content or 404 Not Found
```

---

## Question 4: E-Commerce Product API

### Endpoints

#### GET /api/products
Get all products (with optional pagination)
```
Example: GET /api/products
Example: GET /api/products?page=0&limit=5
Response: 200 OK
```

#### GET /api/products/{productId}
Get product by ID
```
Example: GET /api/products/1
Response: 200 OK or 404 Not Found
```

#### GET /api/products/category/{category}
Get products by category
```
Example: GET /api/products/category/Electronics
Response: 200 OK
```


#### GET /api/products/brand/{brand}
Get products by brand
```
Example: GET /api/products/brand/Apple
Response: 200 OK
```

#### GET /api/products/search?keyword={keyword}
Search products by keyword
```
Example: GET /api/products/search?keyword=phone
Response: 200 OK
```

#### GET /api/products/price-range?min={min}&max={max}
Get products within price range
```
Example: GET /api/products/price-range?min=100&max=500
Response: 200 OK
```

#### GET /api/products/in-stock
Get products in stock
```
Example: GET /api/products/in-stock
Response: 200 OK
```

#### POST /api/products
Add new product
```json
Request Body:
{
  "name": "iPhone 17 pro max",
  "description": "electronic device",
  "price": 799.99,
  "category": "Electronics",
  "stockQuantity": 25,
  "brand": "Apple"
}
Response: 201 Created
```
<img width="954" height="494" alt="image" src="https://github.com/user-attachments/assets/9c967ff1-093e-49c3-8655-e827417e6c44" />


#### PUT /api/products/{productId}
Update product details
```json
Request Body:
{
  "name": "iPad Pro 2024",
  "description": "Latest tablet device",
  "price": 899.99,
  "category": "Electronics",
  "stockQuantity": 30,
  "brand": "Apple"
}
Response: 200 OK or 404 Not Found
```

#### PATCH /api/products/{productId}/stock?quantity={quantity}
Update stock quantity
```
Example: PATCH /api/products/1/stock?quantity=100
Response: 200 OK or 404 Not Found
```

#### DELETE /api/products/{productId}
Delete product
```
Example: DELETE /api/products/1
Response: 204 No Content or 404 Not Found
```

---

## Question 5: Task Management API

### Endpoints

#### GET /api/tasks
Get all tasks
```
Response: 200 OK
```

#### GET /api/tasks/{taskId}
Get task by ID
```
Example: GET /api/tasks/1
Response: 200 OK or 404 Not Found
```

#### GET /api/tasks/status?completed={true/false}
Get tasks by completion status
```
Example: GET /api/tasks/status?completed=false
Response: 200 OK
```

#### GET /api/tasks/priority/{priority}
Get tasks by priority
```
Example: GET /api/tasks/priority/HIGH
Response: 200 OK
```

#### POST /api/tasks
Create new task
```json
Request Body:
{
  "title": "Review code",
  "description": "Review pull requests",
  "completed": false,
  "priority": "MEDIUM",
  "dueDate": "2026-11-12"
}
Response: 201 Created
```

#### PUT /api/tasks/{taskId}
Update task
```json
Request Body:
{
  "title": "Review code - Updated",
  "description": "Review all pull requests",
  "completed": false,
  "priority": "HIGH",
  "dueDate": "2026-11-11"
}
Response: 200 OK or 404 Not Found
```

#### PATCH /api/tasks/{taskId}/complete
Mark task as completed
```
Example: PATCH /api/tasks/1/complete
Response: 200 OK or 404 Not Found
```

#### DELETE /api/tasks/{taskId}
Delete task
```
Example: DELETE /api/tasks/1
Response: 204 No Content or 404 Not Found
```

---

## Bonus Question: User Profile API

### Endpoints

All responses are wrapped in ApiResponse format:
```json
{
  "success": true,
  "message": "Operation message",
  "data": { ... }
}
```

#### GET /api/users
Get all users
```
Response: 200 OK
```

#### GET /api/users/{userId}
Get user by ID
```
Example: GET /api/users/1
Response: 200 OK or 404 Not Found
```

#### GET /api/users/username/{username}
Get user by username
```
Example: GET /api/users/username/john_doe
Response: 200 OK or 404 Not Found
```

#### GET /api/users/country/{country}
Get users by country
```
Example: GET /api/users/country/USA
Response: 200 OK
```

#### GET /api/users/age-range?min={min}&max={max}
Get users by age range
```
Example: GET /api/users/age-range?min=25&max=30
Response: 200 OK
```

#### GET /api/users/active?active={true/false}
Get users by active status
```
Example: GET /api/users/active?active=true
Response: 200 OK
```

#### POST /api/users
Create user profile
```json
Request Body:
{
  "username": "alice_wonder",
  "email": "alice@example.com",
  "fullName": "Alice Wonder",
  "age": 26,
  "country": "Australia",
  "bio": "Web developer",
  "active": true
}
Response: 201 Created
```

#### PUT /api/users/{userId}
Update user profile
```json
Request Body:
{
  "username": "alice_wonder",
  "email": "alice.wonder@example.com",
  "fullName": "Alice Wonder",
  "age": 27,
  "country": "Australia",
  "bio": "Senior web developer",
  "active": true
}
Response: 200 OK or 404 Not Found
```

#### PATCH /api/users/{userId}/activate
Activate user profile
```
Example: PATCH /api/users/1/activate
Response: 200 OK or 404 Not Found
```

#### PATCH /api/users/{userId}/deactivate
Deactivate user profile
```
Example: PATCH /api/users/1/deactivate
Response: 200 OK or 404 Not Found
```

#### DELETE /api/users/{userId}
Delete user profile
```
Example: DELETE /api/users/1
Response: 200 OK or 404 Not Found
```

---

## Testing with Postman

1. Import the endpoints into Postman
2. Set the base URL to `http://localhost:8080`
3. Test each endpoint with the sample requests provided above
4. Verify the HTTP status codes match the expected responses

## HTTP Status Codes Used

- 200 OK - Successful GET, PUT, PATCH requests
- 201 Created - Successful POST requests
- 204 No Content - Successful DELETE requests
- 404 Not Found - Resource not found

## Notes

- All data is stored in-memory using ArrayList
- Data will be reset when the application restarts
- Sample data is initialized in each controller's constructor
- No database or service layer is used as per assignment requirements
