# Testing Guide

## Quick Start

1. **Start the Application**
   ```bash
   mvn spring-boot:run
   ```
   Or run `RestfulApiApplication.java` from your IDE

2. **Verify Application is Running**
   - Check console for: "Started RestfulApiApplication"
   - Application runs on: http://localhost:8080

## Testing Methods

### Option 1: Using Postman (Recommended)
1. Import `Postman_Collection.json` into Postman
2. All endpoints are pre-configured
3. Test each endpoint by clicking "Send"

### Option 2: Using Browser
- Only for GET requests
- Example: http://localhost:8080/api/books

### Option 3: Using cURL
```bash
# GET request
curl http://localhost:8080/api/books

# POST request
curl -X POST http://localhost:8080/api/books \
  -H "Content-Type: application/json" \
  -d '{"title":"Test Book","author":"Test Author","isbn":"123456","publicationYear":2024}'
```

## Test Scenarios

### Question 1: Library API
1. GET all books (should return 3 books)
2. GET book with ID 1
3. Search for "clean" in title
4. POST a new book
5. DELETE book with ID 1

### Question 2: Student API
1. GET all students (should return 5 students)
2. GET students with major "Computer Science" (should return 3)
3. Filter students with GPA >= 3.5 (should return 3)
4. POST a new student
5. PUT to update student ID 1

### Question 3: Restaurant Menu API
1. GET all menu items (should return 8 items)
2. GET items by category "Appetizer"
3. GET available items (?available=true)
4. Search for "chicken"
5. POST a new menu item
6. PUT to toggle availability of item 1
7. DELETE item 1

### Question 4: E-Commerce API
1. GET all products (should return 10 products)
2. GET products with pagination (?page=0&limit=5)
3. GET products by category "Electronics"
4. GET products by brand "Apple"
5. Search for "phone"
6. GET products in price range (min=100&max=500)
7. GET in-stock products
8. POST a new product
9. PUT to update product 1
10. PATCH to update stock of product 1
11. DELETE product 1

### Question 5: Task Management API
1. GET all tasks (should return 3 tasks)
2. GET tasks by status (?completed=false)
3. GET tasks by priority "HIGH"
4. POST a new task
5. PUT to update task 1
6. PATCH to mark task 1 as complete
7. DELETE task 1

### Bonus: User Profile API
1. GET all users (should return 3 users)
2. GET user by username "john_doe"
3. GET users by country "USA"
4. GET users by age range (min=25&max=30)
5. GET active users (?active=true)
6. POST a new user
7. PUT to update user 1
8. PATCH to activate user 3
9. PATCH to deactivate user 1
10. DELETE user 1

## Expected HTTP Status Codes

- **200 OK**: Successful GET, PUT, PATCH
- **201 Created**: Successful POST
- **204 No Content**: Successful DELETE
- **404 Not Found**: Resource not found

## Common Issues

### Port Already in Use
If port 8080 is busy, change in `application.properties`:
```properties
server.port=8081
```

### Maven Not Found
Install Maven or use the Maven wrapper:
```bash
./mvnw spring-boot:run  # Linux/Mac
mvnw.cmd spring-boot:run  # Windows
```

### Java Version Issues
Ensure Java 17 or higher is installed:
```bash
java -version
```

## Sample Test Results

### Successful GET Request
```
Status: 200 OK
Body: [{"id":1,"title":"Clean Code",...}]
```

### Successful POST Request
```
Status: 201 Created
Body: {"id":4,"title":"New Book",...}
```

### Successful DELETE Request
```
Status: 204 No Content
Body: (empty)
```

### Not Found Request
```
Status: 404 Not Found
Body: (empty)
```
